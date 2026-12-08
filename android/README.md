# HinYerevan Android app

A Trusted Web Activity: the app opens https://hinyerevan.com full screen in Chrome,
so every site update shows up in the app without a new release.

Build (JDK 17 + Android SDK 35):

    gradlew assembleRelease

The release keystore and its passwords are not in the repository. Put a
`keystore.properties` file next to this README:

    storeFile=C:/path/to/hinyerevan-release.jks
    storePassword=...
    keyAlias=hinyerevan
    keyPassword=...

The site must serve `/.well-known/assetlinks.json` with the keystore's SHA-256
fingerprint, otherwise Chrome shows an address bar on top of the app.
Keep the keystore safe: a lost keystore means the app can no longer be updated.