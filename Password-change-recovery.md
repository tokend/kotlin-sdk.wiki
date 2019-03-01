**If you are not familiar with password change and recovery processes in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/password_change_recovery)**

***

## Password change

As soon as password change can be performed only during an active session i.e. after [signing in](https://github.com/tokend/kotlin-sdk/wiki/Sign-in) it is expected that you already have user's wallet info and active account (keypair).

In order to change password a new wallet must be created and extended with the transaction for account signers update. The easiest way to do this is to use `updateWalletPassword` method of the `KeyServer`:

```kotlin
val email = walletInfo.email
val newPassword = "123456".toCharArray()

// Get network params for transaction
val netParams = api
        .general
        .getSystemInfo()
        .execute()
        .get()
        .toNetworkParams()

// Instantiate KeyServer from signed API
val signedKeyServer = KeyServer(signedApi.wallets)

// Perform wallet update
val newWalletInfo = signedKeyServer.updateWalletPassword(
        // Current wallet info obtained from 'getWalletInfo' method.
        currentWalletInfo = walletInfo,
        // Current account instantiated from wallet info secret seed.
        currentAccount = account,
        // New account, must be different from the current one.
        // You can just use 'Account.random()'.
        newAccount = newAccount,
        // New password.
        newPassword = newPassword,
        // KeyValue API request is required to create signers-updating transaction.
        keyValueApi = apiProvider.getApi().v3.keyValue,
        // Signers API request is required to create signers-updating transaction.
        signersApi = apiProvider.getApi().v3.signers,
        // Network params are required to create signers-updating transaction
        networkParams = netParams
)
        .execute()
        .get()
```

## Recovery

Recovery process is simply a password change, but you have to create an account from the recovery seed and get wallet info in a special way:

```kotlin
// Create account from recovery seed
val currentAccount = Account.fromSecretSeed(recoverySeed)

// Create signed API and KeyStorage instances
val signedApi = getSignedApi(currentAccount)
val signedKeyServer = KeyServer(signedApi.wallets)

// Get recovery wallet info.
// Use recovery seed as a password and set `isRecovery` flag to true
val walletInfo = signedKeyServer.getWalletInfo(
        login = email,
        password = recoverySeed,
        isRecovery = true
)
        .execute()
        .get()

// Now you can perform password change as described above
// using created API and KeyServer instances,
// obtained wallet info and recovery account.
```