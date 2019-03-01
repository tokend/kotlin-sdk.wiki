**If you are not familiar with the sign in process in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/sign_in)**


***

To sign in i.e. to get user's wallet and keypair you have to instantiate API with root URL and TFA callback:
```kotlin
val api = TokenDApi(ROOT_URL, tfaCallback = getTfaCallback())
```
Then you have to create `KeyStorage` instance based on wallets API and request wallet info:
```kotlin
val keyServer = KeyServer(api.wallets)
try {
    val walletInfo = keyServer.getWalletInfo(email, password)
                    .execute()
                    .get()
} catch (e1: EmailNotVerifiedException) {
    // Email is not verified
} catch (e2: InvalidCredentialsException) {
    // Invalid credentials
}
```
After the wallet info is got you can create `Account` from the secret seed and start working with TokenD using signed API instance:
```kotlin
val account = Account.fromSecretSeed(walletInfo.secretSeed)
val signedApi = TokenDApi(ROOT_URL, AccountRequestSigner(account), getTfaCallback())
```