**If you are not familiar with the sign up process in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/technical-details/guides/sign_up)**

***

## Create wallet

To sign up you have to instantiate API with root URL and TFA callback:
```kotlin
val api = TokendApi(ROOT_URL, tfaCallback = getTfaCallback())
```

Then you have to create `KeyStorage` instance based on wallets API and request default login params:
```kotlin
val keyStorage = KeyStorage(api.wallets)
val loginParams = keyStorage.getLoginParams()
```
With login params and user's credentials you can create a wallet:

```kotlin
val kdf = loginParams.kdfAttributes
val kdfVersion = loginParams.id
val (wallet, rootAccount, recoveryAccount) =
    KeyStorage.createWallet(email, password, kdf, kdfVersion)
```
Use `KeyStorage` instance to submit the wallet to the system:

```kotlin
try {
    keyStorage.saveWallet(wallet)
} catch (e: EmailAlreadyTakenException) {
    // Email is already taken
}
```
## Verify email

Use `ClientRedirectPayload` to parse verification data from the verification link. Then perform verification request with the parsed payload:

```kotlin
val payload = ClientRedirectPayload.fromUrl(url)

if (payload != null 
        && payload.isSuccessful
        && payload.type == ClientRedirectType.EMAIL_VERIFICATION) {
    api.wallets.verify(payload).execute()
}
```

## Create account

After wallet is created and verified client should [create user](https://tokend.gitlab.io/docs/#create-user) in the API database which in turn triggers account creation. You can do it after email verification or during the first sign in. While account is not created `accounts.getById` for current wallet's account ID will return `404 Not found` error. 

```kotlin
val id = walletInfo.accountId

signedApi
    .users
    .create(id, "not_verified")
    .execute()
```