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
# SDK
-dontwarn com.squareup.**
-dontwarn okio.**
-dontnote retrofit2.Platform
-dontwarn retrofit2.Platform$Java8
-dontwarn java.lang.**
-dontwarn javax.lang.**
-dontwarn javax.annotation.**
-keep class com.google.gson.** { *; }
-keepclassmembers enum * { *; }
-keepclassmembers class * { @com.github.jasminb.jsonapi.annotations.Id <fields>; }
-keep class com.fasterxml.jackson.databind.ObjectMapper {
    public <methods>;
    protected <methods>;
}
-keep class com.fasterxml.jackson.databind.ObjectWriter { public ** writeValueAsString(**); }
-keepnames class com.fasterxml.jackson.** { *; }
-dontwarn com.fasterxml.jackson.databind.**
-keep class * implements com.github.jasminb.jsonapi.ResourceIdHandler
-keep class sun.misc.Unsafe { *; }
-keep class org.codehaus.** { *; }
-keep class com.fasterxml.jackson.annotation.** { *; }
-keep @com.fasterxml.jackson.annotation.JsonIgnoreProperties class * { *; }
-keep @com.fasterxml.jackson.annotation.JsonCreator class * { *; }
-keep @com.fasterxml.jackson.annotation.JsonValue class * { *; }
-keep class com.fasterxml.** { *; }
-keepclassmembers public final enum com.fasterxml.jackson.annotation.JsonAutoDetect$Visibility {
    public static final com.fasterxml.jackson.annotation.JsonAutoDetect$Visibility *;
}

# General
-keepattributes SourceFile,LineNumberTable,*Annotation*,EnclosingMethod,Signature,Exceptions,InnerClasses
```
