**If you are not familiar with password change and recovery processes in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/password_change_recovery)**

***

## Password change

As soon as password change can be performed only during an active session i.e. after [signing in](https://github.com/tokend/kotlin-sdk/wiki/Sign-in) it is expected that you already have user's wallet info and active account (keypair).

In order to change password you have to create a new wallet, extend it with the transaction for account signers update and submit this wallet by existing wallet ID:

```kotlin
// Create new wallet
val (newWallet, newAccount) = KeyStorage.createWallet(email, newPassword, walletInfo.loginParams)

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
val transaction = KeyStorage.createSignersUpdateTransaction(
                    networkParams = netParams,
                    originalAccountId = walletInfo.accountId,
                    currentAccount = currentAccount,
                    signers = signers,
                    newAccount = newAccount
                )

// Add transaction as a wallet relation
newWallet.addTransactionRelation(transaction)

// Update wallet by recovery wallet ID
KeyStorage(signedApi.wallets).updateWallet(walletInfo.walletIdHex, newWallet)
```