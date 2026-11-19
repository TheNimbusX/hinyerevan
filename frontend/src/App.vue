<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, provide, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { removeStuckUiOverlays, isInAppBrowser } from './utils/overlayCleanup'
import { HOME_MAP_RESTORE_KEY } from './utils/navigationRestore'
import { api, apiUrl, getToken, safeAvatarUrl, setToken } from './api'
import { getUiLanguage } from './utils/browserTranslate'
import { formatAuthError } from './utils/authErrors'
import { useI18n } from './i18n'
import siteLogo from './assets/logos/Logo2026.png'
import { scrollUpIfScrolled } from './utils/scrollTop'
import { socialProviderIcon } from './utils/socialProviderIcons'
import ThemeToggle from './components/ThemeToggle.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'
import SiteFooter from './components/SiteFooter.vue'
import FacebookPageBadge from './components/FacebookPageBadge.vue'
import FacebookPageModal from './components/FacebookPageModal.vue'
import VideoLightbox from './components/VideoLightbox.vue'
import HeaderUserMenu from './components/HeaderUserMenu.vue'
import HeaderToolsMenu from './components/HeaderToolsMenu.vue'
import DevAuthGate from './components/DevAuthGate.vue'
import RecaptchaField from './components/RecaptchaField.vue'

const AUTH_RETURN_KEY = 'hinyerevan_auth_return'

const devAuthRequired = computed(() => {
  if (import.meta.env.VITE_DEV_AUTH_REQUIRED === 'true') return true
  if (typeof window === 'undefined') return false
  const host = window.location.hostname
  return (
    host === 'dev.hinyerevan.com'
    || host === 'www.dev.hinyerevan.com'
    || host === '45.138.25.76'
  )
})

const devAuthOk = ref(true)

const menuOpen = ref(false)
const inAppBrowser = isInAppBrowser()
const facebookOpen = ref(false)
const authOpen = ref(false)
const authMode = ref('login')
const authError = ref('')
const authRedirect = ref(null)
const currentUser = ref(null)
provide('currentUser', currentUser)
const authForm = ref({
  login: '',
  uid: '',
  first_name: '',
  last_name: '',
  email: '',
  sex: '2',
  birth_day: '',
  birth_month: '',
  birth_year: '',
  photo: null,
  password: '',
  password_confirmation: '',
  recaptcha_token: '',
  consent: false,
})
const forgotEmail = ref('')
const forgotMessage = ref('')
const forgotLoading = ref(false)
const recaptchaToken = ref('')
const recaptchaField = ref(null)
const registerStep = ref('form')
const registerCode = ref('')
const registerMessage = ref('')
const resendCooldown = ref(0)
let resendTimer = null
const showRegisterPassword = ref(false)
const showLoginPassword = ref(false)
const showRegisterPasswordConfirm = ref(false)
const socialProviders = ref([])
const socialRedirecting = ref(null)
const socialCaptchaRequired = computed(() => Boolean(import.meta.env.VITE_RECAPTCHA_SITE_KEY))
const socialLoginDisabled = computed(
  () => Boolean(socialRedirecting.value)
    || (socialCaptchaRequired.value && !recaptchaToken.value)
    // signing up through a provider still needs the data-processing consent
    || (authMode.value === 'register' && !authForm.value.consent),
)
function providerIcon(id) {
  return socialProviderIcon(id)
}

const router = useRouter()
const route = useRoute()
const isHomeMap = computed(() => route.path === '/')
const { t, currentLanguage } = useI18n()
const photosPublishedCount = ref(null)
const days = Array.from({ length: 31 }, (_, index) => index + 1)
const months = Array.from({ length: 12 }, (_, index) => index + 1)
const years = Array.from({ length: 127 }, (_, index) => new Date().getFullYear() - index)
const needsCaptcha = computed(() => {
  if (!authOpen.value) return false
  if (authMode.value === 'login' || authMode.value === 'forgot') return true
  return authMode.value === 'register' && registerStep.value === 'form'
})

const videosPublishedCount = ref(null)

function formatCount(value) {
  const locale = { hy: 'hy-AM', ru: 'ru-RU', en: 'en-US' }[currentLanguage.value] || 'en-US'
  return Number(value).toLocaleString(locale)
}

const photosNavLabel = computed(() => {
  if (photosPublishedCount.value == null) return t('photos')
  return t('photosMenu', { count: formatCount(photosPublishedCount.value) })
})

const videosNavLabel = computed(() =>
  videosPublishedCount.value ? t('videosMenu', { count: formatCount(videosPublishedCount.value) }) : '',
)

const navItems = computed(() =>
  [
    { key: 'photos', to: '/photos', label: photosNavLabel.value, cls: 'main-nav-link--photos' },
    videosNavLabel.value && {
      key: 'videos',
      to: { path: '/photos', query: { media: 'video' } },
      label: videosNavLabel.value,
      cls: 'main-nav-link--videos',
    },
    { key: 'random', to: '/photos/random', label: t('randomPhoto') },
    { key: 'news', to: '/news', label: t('news'), cls: 'main-nav-link--secondary' },
    { key: 'about', to: '/pages/aboutus', label: t('about'), cls: 'main-nav-link--secondary' },
    { key: 'faq', to: '/pages/faq', label: t('faq'), cls: 'main-nav-link--secondary' },
  ].filter(Boolean),
)

// Links that don't fit the header row move, from the end, into the tools menu.
// The burger menu on narrow screens always lists everything.
const siteHeader = ref(null)
const mainNav = ref(null)
const navOverflow = ref(0)
const overflowNavItems = computed(() =>
  navOverflow.value ? navItems.value.slice(navItems.value.length - navOverflow.value) : [],
)
let fitNavRun = 0
let headerResizeObserver = null

function navContentWidth(nav) {
  const links = [...nav.children].filter((el) => el.offsetWidth > 0)
  const gap = parseFloat(getComputedStyle(nav).columnGap) || 0
  return links.reduce((sum, el) => sum + el.getBoundingClientRect().width, 0) + gap * Math.max(0, links.length - 1)
}

async function fitNav() {
  const run = ++fitNavRun
  if (!window.matchMedia('(min-width: 821px)').matches) {
    navOverflow.value = 0
    return
  }
  navOverflow.value = 0
  await nextTick()
  const max = navItems.value.length - 1
  while (run === fitNavRun && mainNav.value && navOverflow.value < max) {
    if (navContentWidth(mainNav.value) <= mainNav.value.clientWidth + 0.5) break
    navOverflow.value += 1
    await nextTick()
  }
}

// Observe the header, not the nav: the nav width itself changes as links move.
watch(siteHeader, (el) => {
  headerResizeObserver?.disconnect()
  if (!el || typeof ResizeObserver === 'undefined') return
  headerResizeObserver = new ResizeObserver(() => fitNav())
  headerResizeObserver.observe(el)
})

// Labels change with language and counts; the user menu takes room once signed in.
watch(
  () => [navItems.value.map((item) => item.label).join('|'), currentUser.value?.id ?? null],
  () => fitNav(),
  { flush: 'post' },
)

function loadSitePhotoCount() {
  api('/photos/site-stats')
    .then((payload) => {
      const count = Number(payload?.photos_published)
      if (Number.isFinite(count) && count >= 0) {
        photosPublishedCount.value = count
      }
      const videos = Number(payload?.videos_published)
      videosPublishedCount.value = Number.isFinite(videos) ? videos : null
    })
    .catch(() => {})
}

function avatarUrl(user) {
  return safeAvatarUrl(user?.photo, siteLogo)
}

async function loadCurrentUser(retried = false) {
  if (!getToken()) {
    currentUser.value = null
    return
  }
  try {
    currentUser.value = await api('/auth/me')
  } catch (error) {
    // Only a 401 means the token is dead. A dropped request (reload mid-flight,
    // flaky network, timeout) must not log the user out.
    if (error?.status === 401) {
      setToken(null)
      currentUser.value = null
    } else if (!retried) {
      setTimeout(() => loadCurrentUser(true), 1500)
    }
  }
}

function syncAuthState() {
  loadCurrentUser()
}

let socialCallbackConsumed = false

async function handleSocialCallback() {
  if (socialCallbackConsumed) return false

  const route = router.currentRoute.value
  const rawToken = route.query.social_token
  const rawError = route.query.social_error
  const token = Array.isArray(rawToken) ? rawToken[0] : rawToken
  const socialError = Array.isArray(rawError) ? rawError[0] : rawError
  if (!token && !socialError) return false

  socialCallbackConsumed = true

  const cleanQuery = { ...route.query }
  delete cleanQuery.social_token
  delete cleanQuery.social_error
  await router.replace({ path: route.path, query: cleanQuery })

  if (token) {
    setToken(String(token))
    try {
      currentUser.value = await api('/auth/me')
      const returnTo = sessionStorage.getItem(AUTH_RETURN_KEY)
      sessionStorage.removeItem(AUTH_RETURN_KEY)
      if (returnTo && returnTo !== route.fullPath) {
        await router.push(returnTo)
      }
      return true
    } catch (event) {
      setToken(null)
      currentUser.value = null
      openAuth('login')
      authError.value = event?.message || t('socialLoginFailed')
      return true
    }
  }

  if (socialError) {
    openAuth('login')
    authError.value = String(socialError) || t('socialLoginFailed')
    return true
  }

  return false
}

function closeMenu() {
  menuOpen.value = false
  document.documentElement.classList.remove('menu-open')
  document.body.style.overflow = ''
  document.querySelectorAll('.mobile-menu-backdrop').forEach((node) => node.remove())
}

function handleBrandClick() {
  closeMenu()
  if (scrollUpIfScrolled()) return
  sessionStorage.removeItem(HOME_MAP_RESTORE_KEY)
  if (route.path === '/') {
    window.dispatchEvent(new CustomEvent('hinyerevan:reset-home-map'))
  } else {
    router.push({ path: '/', query: {} })
  }
}

function resetUiOverlays() {
  menuOpen.value = false
  removeStuckUiOverlays()
}

function shareSite() {
  const payload = {
    title: 'HinYerevan',
    text: t('tagline'),
    url: window.location.origin,
  }

  if (navigator.share) {
    navigator.share(payload)
  } else {
    navigator.clipboard?.writeText(payload.url)
  }
}

function rememberAuthReturn(path) {
  const target = path || router.currentRoute.value.fullPath
  if (target && target !== '/') {
    sessionStorage.setItem(AUTH_RETURN_KEY, target)
  }
}

function openAuth(mode = 'login') {
  authMode.value = mode
  authError.value = ''
  forgotMessage.value = ''
  recaptchaToken.value = ''
  showRegisterPassword.value = false
  showRegisterPasswordConfirm.value = false
  authOpen.value = true
  closeMenu()
}

async function submitForgotPassword() {
  if (forgotLoading.value) return

  const email = forgotEmail.value.trim()
  if (!email) {
    authError.value = t('emailRequired')
    return
  }

  if (import.meta.env.VITE_RECAPTCHA_SITE_KEY && !recaptchaToken.value) {
    authError.value = t('captchaRequired')
    return
  }

  authError.value = ''
  forgotMessage.value = ''
  forgotLoading.value = true

  try {
    const payload = await api('/auth/forgot-password', {
      method: 'POST',
      body: { email, lang: getUiLanguage(), recaptcha_token: recaptchaToken.value },
      timeoutMs: 20000,
    })
    forgotMessage.value = payload?.message || t('forgotPasswordSent')
  } catch (event) {
    authError.value = formatAuthError(event, t)
    recaptchaField.value?.reset()
  } finally {
    forgotLoading.value = false
  }
}

function showForgotPassword() {
  authMode.value = 'forgot'
  authError.value = ''
  forgotMessage.value = ''
  if (String(authForm.value.login).includes('@')) {
    forgotEmail.value = authForm.value.login.trim()
  }
}

function requireAuthForUpload() {
  if (currentUser.value || getToken()) {
    router.push('/photos/add')
    closeMenu()
    return
  }

  authRedirect.value = '/photos/add'
  openAuth('login')
}

async function submitAuth() {
  authError.value = ''
  registerMessage.value = ''
  try {
    if (authMode.value === 'register' && registerStep.value === 'form') {
      await sendRegisterCode()
      return
    }

    if (authMode.value === 'login' && import.meta.env.VITE_RECAPTCHA_SITE_KEY && !recaptchaToken.value) {
      throw new Error(t('captchaRequired'))
    }

    const payload = authMode.value === 'login'
      ? await api('/auth/login', {
          method: 'POST',
          body: {
            login: authForm.value.login,
            password: authForm.value.password,
            recaptcha_token: recaptchaToken.value,
            lang: getUiLanguage(),
          },
        })
      : await confirmRegister()

    setToken(payload.token)
    currentUser.value = payload.user
    authOpen.value = false
    const next = authRedirect.value
    authRedirect.value = null
    registerStep.value = 'form'
    registerCode.value = ''
    recaptchaToken.value = ''
    if (next && router.currentRoute.value.fullPath !== next) {
      await router.push(next)
    }
  } catch (event) {
    authError.value = formatAuthError(event, t)
    recaptchaField.value?.reset()
  }
}

async function sendRegisterCode() {
  if (!authForm.value.consent) {
    throw new Error(t('consentRequired'))
  }

  if (import.meta.env.VITE_RECAPTCHA_SITE_KEY && !recaptchaToken.value) {
    throw new Error(t('captchaRequired'))
  }

  const body = new FormData()
  Object.entries(authForm.value).forEach(([key, value]) => {
    if (key === 'consent') return
    if (value !== null && value !== undefined && value !== '') {
      body.append(key, value)
    }
  })
  body.append('consent', '1')
  body.append('lang', getUiLanguage())
  body.set('recaptcha_token', recaptchaToken.value)

  await api('/auth/register/send-code', { method: 'POST', body })
  registerStep.value = 'verify'
  registerMessage.value = t('registerCodeSent')
  recaptchaToken.value = ''
  recaptchaField.value?.reset()
}

async function confirmRegister() {
  return api('/auth/register/confirm', {
    method: 'POST',
    body: {
      email: authForm.value.email,
      code: registerCode.value,
      lang: getUiLanguage(),
    },
  })
}

function backToRegisterForm() {
  registerStep.value = 'form'
  registerCode.value = ''
  registerMessage.value = ''
  authError.value = ''
  resendCooldown.value = 0
  clearInterval(resendTimer)
}

async function resendRegisterCode() {
  if (resendCooldown.value > 0) return
  authError.value = ''
  try {
    await sendRegisterCode()
    resendCooldown.value = 60
    clearInterval(resendTimer)
    resendTimer = setInterval(() => {
      resendCooldown.value--
      if (resendCooldown.value <= 0) {
        resendCooldown.value = 0
        clearInterval(resendTimer)
      }
    }, 1000)
  } catch (err) {
    authError.value = formatAuthError(err)
  }
}

function selectAvatar(event) {
  authForm.value.photo = event.target.files[0] || null
}

function socialLogin(providerId) {
  if (authMode.value === 'register' && !authForm.value.consent) {
    authError.value = t('consentRequired')
    return
  }
  if (socialCaptchaRequired.value && !recaptchaToken.value) {
    authError.value = t('captchaRequired')
    return
  }
  rememberAuthReturn(authRedirect.value)
  socialRedirecting.value = providerId
  window.location.href = apiUrl(`/auth/social/${providerId}/redirect`)
}

async function loadSocialProviders() {
  try {
    socialProviders.value = await api('/auth/social/providers')
  } catch {
    socialProviders.value = []
  }
}

function handleOpenAuth(event) {
  const mode = event?.detail?.mode || 'login'
  authRedirect.value = event?.detail?.redirect || null
  openAuth(mode)
}

watch(isHomeMap, (home) => {
  document.documentElement.classList.toggle('home-map-page', home)
}, { immediate: true })

watch(authMode, () => {
  registerStep.value = 'form'
  registerCode.value = ''
  registerMessage.value = ''
  recaptchaToken.value = ''
})

// A stale "username taken" must not outlive the edit that fixes it.
watch(
  () => [authForm.value.uid, authForm.value.email, authForm.value.login],
  () => {
    if (authError.value) authError.value = ''
  },
)

watch(menuOpen, (open) => {
  if (open) {
    document.documentElement.classList.add('menu-open')
    document.body.style.overflow = 'hidden'
    return
  }
  document.documentElement.classList.remove('menu-open')
  document.body.style.overflow = ''
})

function openFacebookModal() {
  facebookOpen.value = true
}

function handleOpenFacebook() {
  openFacebookModal()
}

function closeFacebookModal() {
  facebookOpen.value = false
  const route = router.currentRoute.value
  if (route.query.facebook) {
    const cleanQuery = { ...route.query }
    delete cleanQuery.facebook
    router.replace({ path: route.path, query: cleanQuery })
  }
}

async function onDevAuthOk() {
  devAuthOk.value = true
  await handleSocialCallback()
  if (!currentUser.value) {
    await loadCurrentUser()
  }
  loadSocialProviders()
  loadSitePhotoCount()
  if (router.currentRoute.value.query.facebook === '1') {
    openFacebookModal()
  }
}

async function ensureDevAuth() {
  if (!devAuthRequired.value) {
    devAuthOk.value = true
    return
  }
  try {
    const status = await api('/dev-auth/status')
    devAuthOk.value = Boolean(status?.ok)
  } catch {
    devAuthOk.value = false
  }
}

onMounted(async () => {
  await ensureDevAuth()
  if (!devAuthOk.value) return

  await handleSocialCallback()
  if (!currentUser.value) {
    await loadCurrentUser()
  }
  loadSocialProviders()
  loadSitePhotoCount()
  if (router.currentRoute.value.query.facebook === '1') {
    openFacebookModal()
  }
  window.addEventListener('hinyerevan:auth-changed', syncAuthState)
  window.addEventListener('hinyerevan:open-auth', handleOpenAuth)
  window.addEventListener('hinyerevan:open-facebook', handleOpenFacebook)
  window.addEventListener('hinyerevan:photos-changed', loadSitePhotoCount)
  window.addEventListener('pageshow', resetUiOverlays)
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'visible') resetUiOverlays()
  })
  resetUiOverlays()
  // Widths change once web fonts arrive.
  document.fonts?.ready.then(() => fitNav())
})

router.afterEach(() => {
  closeMenu()
})

onBeforeUnmount(() => {
  document.documentElement.classList.remove('home-map-page')
  document.body.style.overflow = ''
  window.removeEventListener('hinyerevan:auth-changed', syncAuthState)
  window.removeEventListener('hinyerevan:open-auth', handleOpenAuth)
  window.removeEventListener('hinyerevan:open-facebook', handleOpenFacebook)
  window.removeEventListener('hinyerevan:photos-changed', loadSitePhotoCount)
  window.removeEventListener('pageshow', resetUiOverlays)
  headerResizeObserver?.disconnect()
  clearInterval(resendTimer)
})
</script>

<template>
  <DevAuthGate v-if="devAuthRequired && !devAuthOk" @authenticated="onDevAuthOk" />
  <div v-else class="app-shell" :class="{ 'app-shell--home-map': isHomeMap }">
    <header ref="siteHeader" class="site-header notranslate" :class="{ 'has-nav-overflow': navOverflow > 0 }">
      <div class="site-header-inner">
        <button type="button" class="brand" @click="handleBrandClick">
          <img class="brand-logo" :src="siteLogo" alt="HinYerevan" />
          <span class="brand-text">
            <strong>HinYerevan<em>.com</em></strong>
            <small>{{ t('tagline') }}</small>
          </span>
        </button>

        <div class="header-menu" :class="{ open: menuOpen }">
          <nav ref="mainNav" class="main-nav" aria-label="Primary navigation">
            <RouterLink
              v-for="(item, index) in navItems"
              :key="item.key"
              class="main-nav-link"
              :class="[item.cls, { 'is-overflow': index >= navItems.length - navOverflow }]"
              :to="item.to"
              @click="closeMenu"
            >
              {{ item.label }}
            </RouterLink>
          </nav>

          <div class="header-tools">
            <div class="header-tools-primary">
              <div class="header-tools-row">
                <LanguageSwitcher />
                <ThemeToggle />
              </div>
              <button class="nav-button header-action" type="button" @click="requireAuthForUpload">{{ t('addPhoto') }}</button>
            </div>
            <HeaderToolsMenu :links="overflowNavItems" @add-photo="requireAuthForUpload" />
            <HeaderUserMenu v-if="currentUser" :user="currentUser" @close="closeMenu" />
            <button v-else class="button button-small" type="button" @click="openAuth('login')">{{ t('signIn') }}</button>
          </div>
        </div>

        <button
          class="menu-toggle"
          type="button"
          :class="{ open: menuOpen }"
          :aria-expanded="menuOpen"
          aria-label="Menu"
          @click="menuOpen = !menuOpen"
        >
          <span class="menu-toggle-box" aria-hidden="true">
            <span></span>
            <span></span>
            <span></span>
          </span>
        </button>
      </div>
    </header>

    <Transition name="menu-backdrop" :css="!inAppBrowser">
      <button
        v-if="menuOpen"
        type="button"
        class="mobile-menu-backdrop"
        aria-label="Close menu"
        tabindex="-1"
        @click="closeMenu"
      />
    </Transition>

    <main class="site-content">
      <RouterView />
    </main>

    <SiteFooter />

    <FacebookPageBadge @open="openFacebookModal" />
    <FacebookPageModal :open="facebookOpen" @close="closeFacebookModal" />

    <VideoLightbox />

    <Teleport to="body">
      <div v-if="authOpen" class="auth-modal-backdrop">
        <section class="auth-modal" role="dialog" aria-modal="true">
          <button class="auth-close" type="button" @click="authOpen = false" :aria-label="t('cancel')" />

          <header class="auth-modal__head">
            <h2>{{ authMode === 'forgot' ? t('forgotPasswordTitle') : authMode === 'login' ? t('signIn') : t('createAccount') }}</h2>
            <p>{{
              authMode === 'forgot'
                ? t('forgotPasswordIntro')
                : authMode === 'login'
                  ? t('loginIntro')
                  : registerStep === 'verify'
                    ? t('registerVerifyIntro')
                    : t('registerIntro')
            }}</p>
          </header>

          <div v-if="authMode !== 'forgot' && registerStep === 'form'" class="auth-tabs">
            <button type="button" :class="{ on: authMode === 'login' }" @click="authMode = 'login'">{{ t('login') }}</button>
            <button type="button" :class="{ on: authMode === 'register' }" @click="authMode = 'register'">{{ t('register') }}</button>
          </div>

          <RecaptchaField
            v-if="needsCaptcha && authMode !== 'register'"
            ref="recaptchaField"
            v-model:token="recaptchaToken"
            :active="needsCaptcha"
            class="auth-captcha-top"
          />

          <template v-if="authMode !== 'forgot' && registerStep === 'form'">
            <div v-if="socialProviders.length" class="auth-social">
              <button
                v-for="provider in socialProviders"
                :key="provider.id"
                type="button"
                class="auth-social__btn"
                :class="[`auth-social__btn--${provider.id}`, { 'is-loading': socialRedirecting === provider.id }]"
                :disabled="socialLoginDisabled"
                :aria-label="provider.label"
                @click="socialLogin(provider.id)"
              >
                <span class="auth-social__icon" v-html="providerIcon(provider.id)"></span>
              </button>
            </div>
            <p v-else class="auth-social-empty">{{ t('socialLoginNoneConfigured') }}</p>
            <p
              v-if="socialProviders.length && authMode === 'register' && !authForm.consent"
              class="auth-social-hint"
            >
              {{ t('consentRequired') }}
            </p>
            <p
              v-else-if="socialProviders.length && socialCaptchaRequired && !recaptchaToken"
              class="auth-social-hint"
            >
              {{ t('captchaSocialHint') }}
            </p>
            <label v-if="authMode === 'register'" class="consent-check">
              <input v-model="authForm.consent" type="checkbox" />
              <span>
                {{ t('consentIntro') }}
                <RouterLink to="/pages/agreement" target="_blank">{{ t('agreement') }}</RouterLink>
                {{ t('consentAnd') }}
                <RouterLink to="/pages/privacy" target="_blank">{{ t('privacyPolicy') }}</RouterLink>.
              </span>
            </label>
          </template>

          <p v-if="authMode !== 'forgot' && registerStep === 'form' && socialProviders.length" class="auth-divider"><span>{{ t('orContinueWithEmail') }}</span></p>

          <form v-if="authMode === 'forgot'" class="auth-form" @submit.prevent="submitForgotPassword">
            <input
              v-model="forgotEmail"
              type="email"
              :placeholder="t('email')"
              :disabled="forgotLoading"
              required
            />
            <p v-if="forgotMessage" class="success">{{ forgotMessage }}</p>
            <p v-if="authError" class="error">{{ authError }}</p>
            <button class="button" type="submit" :disabled="forgotLoading">
              {{ forgotLoading ? t('forgotPasswordSending') : t('sendResetLink') }}
            </button>
            <button class="link-button auth-forgot-back" type="button" :disabled="forgotLoading" @click="authMode = 'login'">
              {{ t('backToLogin') }}
            </button>
          </form>

          <form v-else class="auth-form" @submit.prevent="submitAuth">
            <template v-if="authMode === 'register' && registerStep === 'verify'">
              <p v-if="registerMessage" class="success">{{ registerMessage }}</p>
              <label class="register-field">
                <span>{{ t('verificationCode') }}</span>
                <input
                  v-model="registerCode"
                  inputmode="numeric"
                  pattern="[0-9]{6}"
                  maxlength="6"
                  minlength="6"
                  :placeholder="t('verificationCode')"
                  required
                />
              </label>
              <button
                class="link-button auth-resend-btn"
                type="button"
                :disabled="resendCooldown > 0"
                @click="resendRegisterCode"
              >
                {{ t('registerResendHint') }}
                <template v-if="resendCooldown > 0"> {{ t('resendCodeBtn') }} ({{ resendCooldown }})</template>
                <template v-else> {{ t('resendCodeBtn') }}</template>
              </button>
              <button class="button" type="submit">{{ t('registerConfirm') }}</button>
              <button class="link-button auth-forgot-back" type="button" @click="backToRegisterForm">
                {{ t('backToLogin') }}
              </button>
              <p v-if="authError" class="error">{{ authError }}</p>
            </template>
            <template v-else>
            <input v-if="authMode === 'login'" v-model="authForm.login" :placeholder="t('usernameOrEmail')" required />
            <template v-else>
              <label class="register-field">
                <span>{{ t('firstName') }}</span>
                <input v-model="authForm.first_name" :placeholder="t('firstName')" minlength="3" required />
                <small>{{ t('firstNameHelp') }}</small>
              </label>
              <label class="register-field">
                <span>{{ t('lastName') }}</span>
                <input v-model="authForm.last_name" :placeholder="t('lastName')" minlength="3" required />
                <small>{{ t('lastNameHelp') }}</small>
              </label>
              <label class="register-field">
                <span>{{ t('email') }}</span>
                <input v-model="authForm.email" type="email" :placeholder="t('email')" required />
                <small>{{ t('emailHelp') }}</small>
              </label>
              <label class="register-field">
                <span>{{ t('sex') }}</span>
                <select v-model="authForm.sex">
                  <option value="2">{{ t('sexUnset') }}</option>
                  <option value="1">{{ t('male') }}</option>
                  <option value="0">{{ t('female') }}</option>
                </select>
                <small>{{ t('sexHelp') }}</small>
              </label>
              <label class="register-field">
                <span>{{ t('birthDate') }}</span>
                <div class="birth-grid">
                  <select v-model="authForm.birth_day">
                    <option value="">{{ t('day') }}</option>
                    <option v-for="day in days" :key="day" :value="day">{{ day }}</option>
                  </select>
                  <select v-model="authForm.birth_month">
                    <option value="">{{ t('month') }}</option>
                    <option v-for="month in months" :key="month" :value="month">{{ month }}</option>
                  </select>
                  <select v-model="authForm.birth_year">
                    <option value="">{{ t('year') }}</option>
                    <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
                  </select>
                </div>
                <small>{{ t('birthDateHelp') }}</small>
              </label>
              <label class="file-picker register-avatar">
                <input type="file" accept="image/*" @change="selectAvatar" />
                <span>{{ authForm.photo?.name || t('mainPhoto') }}</span>
                <small>{{ t('mainPhotoHelp') }}</small>
              </label>
              <label class="register-field">
                <span>{{ t('username') }}</span>
                <input v-model="authForm.uid" :placeholder="t('username')" minlength="3" pattern="[A-Za-z0-9]+" required />
                <small>{{ t('usernameHelp') }}</small>
              </label>
            </template>
            <template v-if="authMode === 'register' && registerStep === 'form'">
              <label class="password-field">
                <input
                  v-model="authForm.password"
                  :type="showRegisterPassword ? 'text' : 'password'"
                  :placeholder="t('password')"
                  required
                />
                <button
                  type="button"
                  class="password-toggle"
                  :aria-label="showRegisterPassword ? t('hidePassword') : t('showPassword')"
                  @click="showRegisterPassword = !showRegisterPassword"
                >
                  <svg v-if="showRegisterPassword" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                    <path fill="none" stroke="currentColor" stroke-width="2" d="M3 3l18 18M10.5 10.7A3 3 0 0 0 12 15a3 3 0 0 0 2.8-2.1M6.7 6.8C4.6 8.1 3 10 3 10s3 7 9 7c1.5 0 2.9-.4 4.1-1M14 5.2C15.3 4.8 16.6 4.6 18 4.6c6 0 9 7 9 7s-1.2 2.1-3.4 3.6" stroke-linecap="round" />
                  </svg>
                  <svg v-else viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                    <path fill="none" stroke="currentColor" stroke-width="2" d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12z" />
                    <circle cx="12" cy="12" r="3" fill="none" stroke="currentColor" stroke-width="2" />
                  </svg>
                </button>
              </label>
            </template>
            <label v-else class="password-field">
              <input
                v-model="authForm.password"
                :type="showLoginPassword ? 'text' : 'password'"
                :placeholder="t('password')"
                autocomplete="current-password"
                required
              />
              <button
                type="button"
                class="password-toggle"
                :aria-label="showLoginPassword ? t('hidePassword') : t('showPassword')"
                @click="showLoginPassword = !showLoginPassword"
              >
                <svg v-if="showLoginPassword" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                  <path fill="none" stroke="currentColor" stroke-width="2" d="M3 3l18 18M10.5 10.7A3 3 0 0 0 12 15a3 3 0 0 0 2.8-2.1M6.7 6.8C4.6 8.1 3 10 3 10s3 7 9 7c1.5 0 2.9-.4 4.1-1M14 5.2C15.3 4.8 16.6 4.6 18 4.6c6 0 9 7 9 7s-1.2 2.1-3.4 3.6" stroke-linecap="round" />
                </svg>
                <svg v-else viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                  <path fill="none" stroke="currentColor" stroke-width="2" d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12z" />
                  <circle cx="12" cy="12" r="3" fill="none" stroke="currentColor" stroke-width="2" />
                </svg>
              </button>
            </label>
            <button
              v-if="authMode === 'login'"
              type="button"
              class="link-button auth-forgot-link"
              @click="showForgotPassword"
            >
              {{ t('forgotPassword') }}
            </button>
            <template v-if="authMode === 'register'">
              <label class="password-field">
                <input
                  v-model="authForm.password_confirmation"
                  :type="showRegisterPasswordConfirm ? 'text' : 'password'"
                  :placeholder="t('passwordConfirmation')"
                  required
                />
                <button
                  type="button"
                  class="password-toggle"
                  :aria-label="showRegisterPasswordConfirm ? t('hidePassword') : t('showPassword')"
                  @click="showRegisterPasswordConfirm = !showRegisterPasswordConfirm"
                >
                  <svg v-if="showRegisterPasswordConfirm" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                    <path fill="none" stroke="currentColor" stroke-width="2" d="M3 3l18 18M10.5 10.7A3 3 0 0 0 12 15a3 3 0 0 0 2.8-2.1M6.7 6.8C4.6 8.1 3 10 3 10s3 7 9 7c1.5 0 2.9-.4 4.1-1M14 5.2C15.3 4.8 16.6 4.6 18 4.6c6 0 9 7 9 7s-1.2 2.1-3.4 3.6" stroke-linecap="round" />
                  </svg>
                  <svg v-else viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                    <path fill="none" stroke="currentColor" stroke-width="2" d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12z" />
                    <circle cx="12" cy="12" r="3" fill="none" stroke="currentColor" stroke-width="2" />
                  </svg>
                </button>
              </label>
              <small class="form-help">{{ t('passwordHelp') }}</small>
            </template>
            <RecaptchaField
              v-if="needsCaptcha && authMode === 'register'"
              ref="recaptchaField"
              v-model:token="recaptchaToken"
              :active="needsCaptcha"
              class="auth-captcha-bottom"
            />
            <button class="button" type="submit">{{ t('continue') }}</button>
            <p v-if="authError" class="error">{{ authError }}</p>
            </template>
          </form>
        </section>
      </div>
    </Teleport>
  </div>
</template>

<style lang="scss">
// ---------- Top navigation (floating pill) -----------------------
$home-sidebar-w: 320px;

.site-header {
  position: fixed;
  top: 14px;
  left: 0;
  right: 0;
  z-index: 900;
  width: calc(100% - 32px);
  max-width: 1248px;
  margin-inline: auto;
  border: 1px solid rgba($ink, 0.06);
  border-radius: $radius-pill;
  background: rgba($bg, 0.7);
  backdrop-filter: blur(24px) saturate(180%);
  -webkit-backdrop-filter: blur(24px) saturate(180%);
  box-shadow: $shadow-md;
  container-type: inline-size;
  container-name: site-header;

  @include mq-down($bp-md) {
    top: 10px;
    width: calc(100% - 20px);
    border-radius: $radius-lg;
    background: rgba($bg, 0.96);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}

.site-header-inner {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 20px;
  height: 56px;
  min-width: 0;
  padding: 0 14px 0 18px;

  @include mq-up($bp-md) {
    display: flex;
    gap: 12px;
  }

  @include mq-down($bp-md) {
    grid-template-columns: minmax(0, 1fr) auto;
    gap: 10px;
    height: 52px;
    padding: 0 8px 0 12px;
  }
}

.header-menu {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 12px;
  min-width: 0;
  width: 100%;

  @include mq-up($bp-md) {
    display: flex;
    flex: 1;
    align-items: center;
    gap: 8px;
  }

  .main-nav {
    justify-self: center;
    grid-column: 1;
  }

  .header-tools {
    grid-column: 2;
  }

  @include mq-down($bp-md) {
    display: none;
    position: fixed;
    top: calc(10px + 52px + 10px);
    left: 50%;
    z-index: 890;
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
    width: min(400px, calc(100vw - 24px));
    max-height: min(72vh, calc(100vh - 90px));
    padding: 12px;
    border: 1px solid rgba($ink, 0.08);
    border-radius: $radius-lg;
    background: rgba($surface, 0.97);
    backdrop-filter: blur(20px) saturate(160%);
    -webkit-backdrop-filter: blur(20px) saturate(160%);
    box-shadow: 0 24px 60px rgba(20, 24, 34, 0.22);
    overflow-x: hidden;
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
    transform: translateX(-50%) translateY(-10px) scale(0.98);
    opacity: 0;
    pointer-events: none;
    transition:
      opacity 0.22s ease,
      transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);

    &.open {
      display: flex;
      transform: translateX(-50%) translateY(0) scale(1);
      opacity: 1;
      pointer-events: auto;
    }

    .main-nav,
    .header-tools {
      grid-column: auto;
      justify-self: stretch;
    }
  }
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
  min-width: 0;
  padding: 0;
  border: 0;
  background: none;
  color: $ink;
  text-decoration: none;
  cursor: pointer;
  @include interactive((transform, opacity));

  &:hover {
    transform: translateY(-1px);
  }

  &:focus-visible {
    outline: 2px solid rgba($primary, 0.4);
    outline-offset: 4px;
    border-radius: 12px;
  }
}

.brand-logo {
  width: 38px;
  height: 38px;
  border-radius: 10px;
  object-fit: cover;
  background: #fff;
  box-shadow: 0 6px 14px rgba(20, 24, 34, 0.12);
}

.brand-text {
  display: grid;
  gap: 2px;
  align-content: center;
  line-height: 1;

  strong {
    font-family: $font-serif;
    font-size: 1.2857rem;
    font-weight: 500;
    line-height: 1;
    letter-spacing: -0.01em;
    color: $ink;
    white-space: nowrap;

    em {
      font-style: normal;
      font-weight: 400;
      color: inherit;
    }
  }

  small {
    color: $muted;
    font-size: 0.7857rem;
    font-weight: 400;
    letter-spacing: 0.005em;
    line-height: 1;
    white-space: nowrap;
  }

  @include mq-down($bp-sm) {
    small {
      display: none;
    }
  }
}

.main-nav {
  display: flex;
  align-items: center;
  gap: 4px;
  min-width: 0;

  @include mq-up($bp-md) {
    flex: 1;
    justify-content: center;
    overflow: hidden;
  }

  @include mq-down($bp-md) {
    display: grid;
    gap: 4px;
    width: 100%;
  }

  a {
    position: relative;
    flex-shrink: 0;
    padding: 8px 12px;
    color: rgba($ink, 0.82);
    font-size: 0.9286rem;
    font-weight: 500;
    text-decoration: none;
    border-radius: $radius-pill;
    white-space: nowrap;
    @include interactive((color, background));

    &:hover {
      color: $ink;
      background: rgba($ink, 0.04);
    }

    &.router-link-active {
      color: $ink;

      &::after {
        content: '';
        position: absolute;
        left: 50%;
        bottom: 2px;
        width: 18px;
        height: 2px;
        border-radius: 999px;
        background: $accent;
        transform: translateX(-50%);
      }
    }

    @include focus-ring(rgba($primary, 0.4), 2px);
  }
}

// Burgundy pill, same gradient as the map clusters.
.main-nav a.main-nav-link.main-nav-link--photos {
  color: #fff;
  border-color: transparent;
  font-size: 1.0714rem;
  font-weight: 700;
  background: linear-gradient(145deg, #d6493b, #8a1c14);
  box-shadow: 0 3px 8px rgba(138, 28, 20, 0.3);

  &:hover,
  &.router-link-active {
    color: #fff;
    background: linear-gradient(145deg, #c43d30, #6f160f);
  }

  &.router-link-active::after {
    background: #fff;
  }
}

.main-nav a.main-nav-link--videos {
  color: $ink;
  font-weight: 600;
}

.header-tools {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;

  @include mq-down($bp-md) {
    display: grid;
    gap: 8px;
    width: 100%;
  }
}

.header-tools-primary {
  display: flex;
  align-items: center;
  gap: 8px;

  @include mq-down($bp-md) {
    display: grid;
    gap: 8px;
    width: 100%;
  }
}

html.home-map-page {
  --home-sidebar-w: #{$home-sidebar-w};
}

html.home-map-page,
.app-shell--home-map {
  @include mq-up($bp-md) {
    .site-header {
      left: calc(#{$home-sidebar-w} + 16px);
      right: 16px;
      width: auto;
      max-width: none;
      margin-inline: 0;
      border-radius: $radius-pill;
    }

    .site-header .brand {
      display: none;
    }

    .facebook-page-badge--floating {
      display: none;
    }
  }
}

@include mq-up($bp-md) {
  @container site-header (max-width: 1060px) {
    .brand-text small {
      display: none;
    }
  }

  .main-nav a.main-nav-link.is-overflow {
    display: none;
  }

  .site-header.has-nav-overflow .header-tools-menu {
    display: block;
  }

  @container site-header (max-width: 1380px) {
    .header-tools-primary {
      display: none;
    }

    .header-tools-menu {
      display: block;
    }
  }

  @container site-header (max-width: 880px) {
    .main-nav {
      gap: 2px;
    }

    .main-nav a {
      padding: 8px 9px;
    }
  }

  @container site-header (max-width: 620px) {
    .brand-text {
      display: none;
    }

    .header-user-name {
      display: none;
    }

    .header-user-trigger {
      padding-right: 6px;
    }

    .main-nav a {
      padding: 8px 7px;
      font-size: 0.8571rem;
    }
  }
}

@include mq-down($bp-md) {
  .header-tools-menu {
    display: none !important;
  }
}

.header-tools-row {
  display: contents;

  @include mq-down($bp-md) {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 8px;
    align-items: center;
    width: 100%;

    .language-switcher {
      grid-column: 1;
      min-width: 0;
    }

    .theme-toggle {
      grid-column: 2;
      justify-self: end;
    }
  }
}

.header-action {
  padding: 8px 14px;
  border: 1px solid $line;
  border-radius: $radius-pill;
  background: $surface;
  color: $ink;
  cursor: pointer;
  font-size: 0.8571rem;
  font-weight: 500;
  @include interactive((background, color, border-color, transform));

  &:hover {
    color: #fff;
    border-color: $ink;
    background: $ink;
    transform: translateY(-1px);
  }

  @include focus-ring(rgba($primary, 0.4), 2px);
}

.language-switcher {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  padding: 3px;
  border: 1px solid $line;
  border-radius: $radius-pill;
  background: $surface;

  button {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 5px 8px;
    border: 0;
    border-radius: $radius-pill;
    background: transparent;
    color: $muted;
    cursor: pointer;
    font-size: 0.7857rem;
    font-weight: 500;
    @include interactive((color, background));

    &:hover {
      color: $ink;
      background: rgba($ink, 0.05);
    }

    &.active {
      color: $ink;
      background: rgba($ink, 0.08);
    }

    @include focus-ring(rgba($primary, 0.4), 2px);
  }
}

.flag {
  width: 16px;
  height: 11px;
  border-radius: 2px;
  object-fit: cover;
}

.header-user {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 4px 12px 4px 4px;
  border: 1px solid $line;
  border-radius: $radius-pill;
  background: $surface;
  color: $ink;
  font-size: 0.9286rem;
  font-weight: 500;
  text-decoration: none;
  @include interactive((background, transform, border-color));

  &:hover {
    border-color: $ink;
    transform: translateY(-1px);
  }

  img {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    object-fit: cover;
    background: $bg;
  }

  @include focus-ring(rgba($primary, 0.4), 2px);
}

// ---------- Burger + mobile drawer -------------------------------
.menu-toggle {
  display: none;

  @include mq-down($bp-md) {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 40px;
    height: 40px;
    padding: 0;
    border: 1px solid rgba($ink, 0.1);
    border-radius: 10px;
    background: $surface;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    transition:
      background 0.2s ease,
      border-color 0.2s ease,
      transform 0.2s ease;

    &:hover {
      border-color: $ink;
      transform: translateY(-1px);
    }

    &.open {
      border-color: $ink;
      background: $ink;

      .menu-toggle-box span {
        background: #fff;
      }
    }

    @include focus-ring(rgba($primary, 0.42));
  }
}

.menu-toggle-box {
  display: inline-flex;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 16px;
  height: 16px;

  span {
    display: block;
    width: 16px;
    height: 1.5px;
    border-radius: 999px;
    background: $ink;
    transform-origin: center;
    transition:
      transform 0.28s cubic-bezier(0.22, 1, 0.36, 1),
      opacity 0.18s ease,
      width 0.2s ease;
  }
}

.menu-toggle.open .menu-toggle-box span:nth-child(1) {
  transform: translateY(6.5px) rotate(45deg);
}

.menu-toggle.open .menu-toggle-box span:nth-child(2) {
  opacity: 0;
  transform: scaleX(0);
}

.menu-toggle.open .menu-toggle-box span:nth-child(3) {
  transform: translateY(-6.5px) rotate(-45deg);
}

.mobile-menu-backdrop {
  position: fixed;
  inset: 0;
  z-index: 880;
  border: 0;
  padding: 0;
  background: rgba(12, 16, 24, 0.42);
  cursor: pointer;
}

.menu-backdrop-enter-active,
.menu-backdrop-leave-active {
  transition: opacity 0.22s ease;
}

.menu-backdrop-enter-from,
.menu-backdrop-leave-to {
  opacity: 0;
}

@include mq-down($bp-md) {
  .main-nav a {
    padding: 11px 14px;
    text-align: left;
    border-radius: $radius-md;
    background: $surface-soft;
    border: 1px solid $line;

    &.router-link-active {
      color: #fff;
      background: $ink;
      border-color: $ink;

      &::after {
        display: none;
      }
    }
  }

  .header-tools .header-action,
  .header-tools .header-user-menu,
  .header-tools .header-tools-menu,
  .header-tools .button {
    width: 100%;
    min-height: 44px;
    justify-content: center;
  }
}

// ---------- Auth modal -------------------------------------------
.auth-modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1000;
  display: flex;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  padding: 20px;
  background: rgba(12, 16, 24, 0.55);
  backdrop-filter: blur(6px);
}

.auth-modal {
  position: relative;
  width: min(440px, 100%);
  margin: auto;
  overflow-x: hidden;
  padding: 24px 22px 22px;
  border: 1px solid $line;
  border-radius: $radius-lg;
  background: $surface;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.18);
}

@include mq-down($bp-md) {
  .auth-modal-backdrop {
    padding: 12px;
  }

  .auth-modal {
    padding: 20px 16px 16px;
  }
}

.auth-modal__head {
  margin: 0 0 16px;
  padding-right: 32px;

  h2 {
    margin: 0 0 4px;
    font-size: 1.4286rem;
    font-weight: 600;
  }

  p {
    margin: 0;
    color: $muted;
    font-size: 0.9286rem;
    line-height: 1.45;
  }
}

.auth-close {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 32px;
  height: 32px;
  border: 1px solid $line;
  border-radius: 50%;
  color: $muted;
  background: $surface-soft;
  cursor: pointer;
  padding: 0;

  &::before,
  &::after {
    content: "";
    position: absolute;
    top: 50%;
    left: 50%;
    width: 14px;
    height: 1.7px;
    border-radius: 2px;
    background: currentColor;
  }

  &::before {
    transform: translate(-50%, -50%) rotate(45deg);
  }

  &::after {
    transform: translate(-50%, -50%) rotate(-45deg);
  }

  &:hover {
    color: $ink;
    border-color: $ink;
  }
}

.auth-tabs {
  display: flex;
  gap: 0;
  margin-bottom: 16px;
  border-bottom: 1px solid $line;

  button {
    flex: 1;
    padding: 10px 8px;
    border: 0;
    border-bottom: 2px solid transparent;
    margin-bottom: -1px;
    background: none;
    color: $muted;
    font: inherit;
    font-size: 1rem;
    cursor: pointer;

    &.on {
      color: $ink;
      font-weight: 600;
      border-bottom-color: $primary;
    }
  }
}

.auth-social {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin-bottom: 14px;
}

.auth-social-empty {
  margin: 0 0 14px;
  color: $muted;
  font-size: 0.8571rem;
  line-height: 1.45;
  text-align: center;
}

.auth-captcha-top {
  margin-bottom: 14px;
}

.auth-social-hint {
  margin: -4px 0 14px;
  color: $muted;
  font-size: 0.8571rem;
  line-height: 1.4;
  text-align: center;
}

.auth-social__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  padding: 0;
  border: 1px solid $line;
  border-radius: 8px;
  background: $surface;
  color: $ink;
  cursor: pointer;
  transition:
    transform 0.15s ease,
    box-shadow 0.15s ease,
    border-color 0.15s ease,
    opacity 0.15s ease;

  .auth-social__icon {
    display: inline-flex;
    width: 22px;
    height: 22px;
  }

  .auth-social__icon svg {
    display: block;
    width: 100%;
    height: 100%;
  }

  &:hover:not(:disabled) {
    transform: translateY(-1px);
    border-color: $muted-soft;
    box-shadow: 0 4px 12px rgba(20, 24, 34, 0.1);
  }

  &:disabled {
    opacity: 0.55;
    cursor: wait;
  }

  &.is-loading {
    pointer-events: none;

    .auth-social__icon {
      opacity: 0.45;
    }
  }
}

.auth-divider {
  margin: 0 0 14px;
  color: $muted;
  font-size: 0.8571rem;
  text-align: center;

  span {
    display: inline-block;
    padding: 0 10px;
    background: $surface;
  }

  &::before {
    content: '';
    display: block;
    height: 1px;
    margin-bottom: -8px;
    background: $line;
  }
}

.auth-form {
  display: grid;
  gap: 10px;

  input,
  select {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid $line;
    border-radius: $radius-sm;
    background: $surface;
    font: inherit;
    font-size: 1rem;
  }

  .password-field {
    position: relative;
    display: block;

    input {
      padding-right: 42px;
    }
  }

  .password-toggle {
    position: absolute;
    top: 50%;
    right: 8px;
    transform: translateY(-50%);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 30px;
    height: 30px;
    padding: 0;
    border: 0;
    border-radius: $radius-sm;
    background: transparent;
    color: $muted;
    cursor: pointer;

    &:hover {
      color: $ink;
    }
  }

  .button {
    margin-top: 4px;
    width: 100%;
  }

  .error {
    margin: 0;
    color: #b42318;
    font-size: 0.9286rem;
  }

  .success {
    margin: 0;
    color: $success;
    font-size: 0.9286rem;
  }
}

.auth-forgot-link,
.auth-forgot-back {
  justify-self: start;
  margin: -2px 0 0;
  padding: 0;
  font-size: 0.9286rem;
}

.register-field {
  display: grid;
  gap: 5px;

  span {
    color: $muted;
    font-size: 0.8571rem;
    font-weight: 500;
  }

  small {
    color: $muted;
    font-size: 0.7857rem;
    font-weight: 400;
    line-height: 1.3;
  }
}

.form-help {
  color: $muted;
  font-size: 0.8571rem;
  font-weight: 500;
}

.register-avatar {
  small {
    color: $muted;
    font-size: 0.7857rem;
    font-weight: 400;
  }
}

.birth-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.captcha-retry {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}

.file-picker {
  display: grid;
  min-height: 60px;
  place-items: center;
  padding: 10px;
  border: 2px dashed rgba($primary, 0.25);
  border-radius: $radius-md;
  color: $primary;
  background: $primary-light;
  cursor: pointer;
  text-align: center;
  font-size: 0.8571rem;
  font-weight: 500;
  @include interactive((border-color, background, color));

  &:hover {
    border-color: $primary;
    background: #fff;
  }

  input {
    display: none;
  }

  small {
    color: $muted;
    font-weight: 400;
  }
}
</style>
