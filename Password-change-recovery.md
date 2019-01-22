**If you are not familiar with password change and recovery processes in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/password_change_recovery)**

***

## Password change

As soon as password change can be performed only during an active session i.e. after [signing in](https://github.com/tokend/kotlin-sdk/wiki/Sign-in) it is expected that you already have user's wallet info and active account (keypair).

In order to change password you have to create a new wallet, extend it with the transaction for account signers update and submit this wallet by existing wallet ID:

```kotlin
val email = walletInfo.email
val newPassword = "123456".toCharArray()

// Create new wallet
val (newWallet, newAccount) = KeyServer.createWallet(
        email,
        newPassword,
        walletInfo.loginParams
)

// Get network params for transaction
val netParams = signedApi
        .general
        .getSystemInfo()
        .execute()
        .get()
        .toNetworkParams()

// Get account signers list
val signers = signedApi
        .accounts
        .getSigners(walletInfo.accountId)
        .execute()
        .get()

// Create transaction for signers update
val transaction = KeyServer.createSignersUpdateTransaction(
        networkParams = netParams,
        originalAccountId = walletInfo.accountId,
        currentAccount = currentAccount,
        signers = signers,
        newAccount = newAccount
)

// Add transaction as a wallet relation
newWallet.addTransactionRelation(transaction)

// Update wallet by recovery wallet ID
KeyServer(signedApi.wallets).updateWallet(walletInfo.walletIdHex, newWallet)
```

## Recovery

Recovery process is simply a password change, but you have to create an account from the recovery seed and get wallet info in a special way:

```kotlin
// Create account from recovery seed
val currentAccount = Account.fromSecretSeed(recoverySeed)

// Create signed API and KeyStorage instances
val signedApi = getSignedApi(currentAccount)
val keyServer = KeyServer(signedApi.wallets)

// Get recovery wallet info.
// Use recovery seed as a password and set `isRecovery` flag to true
val walletInfo = keyServer.getWalletInfo(
        login = email,
        password = recoverySeed,
        isRecovery = true
)

// Now you can perform password change 
// using created API and KeyStorage instances
// and obtained wallet info
```