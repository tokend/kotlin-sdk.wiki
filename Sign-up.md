**If you are not familiar with the sign up process in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/technical-details/guides/sign_up)**

***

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
