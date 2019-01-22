**If you are not familiar with the sign up process in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/sign_up)**

***

## Create wallet

To sign up you have to instantiate API with root URL and TFA callback:
```kotlin
val api = TokendApi(ROOT_URL, tfaCallback = getTfaCallback())
```

Using wallets API then instantiate the KeyServer and perform wallet creation:
```kotlin
val keyServer = KeyServer(api.wallets)
try {
    val (wallet, rootAccount, recoveryAccount) =
            keyServer.createAndSaveWallet("vasil@tokend.io", "p@ssw0rd".toCharArray())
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

## Create a user

After wallet is created and verified client should [create user](https://tokend.gitlab.io/docs/#create-user) in the API database which in turn triggers account creation. You can do it after email verification or during the first sign in. While account is not created `accounts.getById` for current wallet's account ID will return `404 Not found` error. 

```kotlin
val id = walletInfo.accountId

signedApi
        .users
        .create(id)
        .execute()
```