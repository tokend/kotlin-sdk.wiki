All interaction with TokenD-based system relies on `TokendApi` instance.

Minimal required data for API initialization is a root URL of the system:
```kotlin
const val ROOT_URL = "https://api.testnet.tokend.org"

val api = TokenDApi(ROOT_URL)
```

However such instance cannot provide full access to the system because of two important points: requests signing and 2Factor authentication. Let's take a closer look on each at them:

## Requests signing
API requests that interacts with sensitive data requires signing by user's `Account` i.e. the keypair. To create API instance with requests signing you have to specify `requestSigner` in the constructor:
```kotlin
val requestSigner = AccountRequestSigner(account)
val signedApi = TokenDApi(ROOT_URL, requestSigner)
```
You can get more info about requests signing in our [Knowledge base](https://tokend.gitbook.io/knowledge-base/technical-details/security#rest-api) or in [API documentation](https://tokend.gitlab.io/docs/#signing-requests)

## 2Factor authentication

In theory any API request may require 2Factor authentication of the user if it is set. For example, sign in may require a code from Google Authenticator. To handle 2FA requests API instance requires `TfaCallback` implementation through which it could get one-time password from user:

```kotlin
val tfaCallback = object : TfaCallback {
    override fun onTfaRequired(exception: NeedTfaException,
                               verifierInterface: TfaVerifier.Interface) {
        val otp = requestAuthenticatorCode()
        verifierInterface.verify(otp)
    }
}

val api = TokenDApi(ROOT_URL, requestSigner, tfaCallback)
```

## User agent
Default User-Agent header is defined by OkHTTP library but can be overriden:
```kotlin
const val USER_AGENT = "TokenD app/1.0"

val api = TokenDApi(ROOT_URL, requestSigner, tfaCallback, userAgent = USER_AGENT)
```

## Logging
HTTP logging is enabled by default and can be disabled:
```kotlin
val api = TokenDApi(ROOT_URL, requestSigner, tfaCallback, withLogs = false)
```

## ProGuard rules for Android
For correct ProGuard minification add following lines to your project's `proguard-rules.pro`:
```proguard
# General reflection
-keepattributes Signature, InnerClasses, EnclosingMethod
-keepattributes RuntimeVisibleAnnotations, RuntimeVisibleParameterAnnotations
-dontwarn javax.annotation.**
-keepclassmembers enum * { *; }

# Retrofit
-dontwarn org.codehaus.**
-keepclassmembers,allowshrinking,allowobfuscation interface * {
    @retrofit2.http.* <methods>;
}

# Jackson
-keep class com.fasterxml.** { *; }
-keep @com.fasterxml.jackson.annotation.** class * { *; }
-dontwarn com.fasterxml.jackson.databind.**

# JSONAPI
-keepclassmembers class * { @com.github.jasminb.jsonapi.annotations.Id <fields>; }
-keep class * implements com.github.jasminb.jsonapi.ResourceIdHandler

# Crypto
-dontwarn net.i2p.crypto.eddsa.**

# Wallet
# Uncomment this if you would like to decode XDRs
#-keep class org.tokend.wallet.xdr.* { *; }
#-dontnote org.tokend.wallet.xdr.*
```
