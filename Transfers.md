**If you are not familiar with transfers in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/transfer)**

***

## Getting recipient's account ID

Technically transfer recipient is defined by the account ID. However for better usability in your client app you can ask user to enter recipient's email and then get the account ID under the hood:

```kotlin
val email = "ole@mailinator.com"
val accountId = signedApi.accounts.getAccountIdByEmail(email).execute.get()
```

## Fees
To perform a transfer you have to load sender's (outgoing) and recipient's (incoming) fees:

```kotlin
val accountId = walletInfo.accountId
val senderFee = signedApi.fees.getByType(
                FeeType.PAYMENT_FEE.value,
                FeeParams(
                        asset,
                        accountId,
                        amount,
                        PaymentFeeType.OUTGOING.value
                )
).execute().get()


val recipientAccountId = getRecipientAccountId()
val recipientFee = signedApi.fees.getByType(
                FeeType.PAYMENT_FEE.value,
                FeeParams(
                        asset,
                        accountId,
                        amount,
                        PaymentFeeType.INCOMING.value
                )
).execute().get()
```
> __Important notice:__ Sender's fee is not necessarily paid in the transferring asset. For example, for transferring 10 bananas (BNN) you may be charged for 1 dollar (USD). Keep it in mind if you want to implement client-side amount validation.

## Transaction

To submit a transfer you have to send a transaction with [`PaymentV2` operation](https://tokend.gitbook.io/knowledge-base/technical-details/operations/payment):

```kotlin
// Get network params for transaction
val netParams = api
                .general
                .getSystemInfo()
                .execute()
                .get()
                .toNetworkParams()

// List of user's balance can be obtained 
// with get account by ID request
// or with get balance details one:
// https://tokend.gitlab.io/docs/?http#get-account-by-id
// https://tokend.gitlab.io/docs/?http#get-account-balances-details
val sourceBalanceId = getBalanceForAsset(asset)

// User can choose to pay recipient's fee
val payRecipientFee = isPayingRecipientFee()

// Compose an operation
val operation = SimplePaymentOpV2(
        sourceBalanceId = sourceBalanceId,
        destAccountId = recipientAccountId,
        amount = netParams.amountToPrecised(amount),
        subject = "Sample payment subject",
        feeData = PaymentFeeDataV2(
                sourceFee = FeeDataV2(
                        fixedFee = networkParams.amountToPrecised(
                                senderFee.fixed
                        ),
                        maxPaymentFee = networkParams.amountToPrecised(
                                senderFee.total
                        ),
                        feeAsset = senderFee.asset,
                        ext = FeeDataV2.FeeDataV2Ext.EmptyVersion()
                ),
                destinationFee = FeeDataV2(
                        fixedFee = networkParams.amountToPrecised(
                                recipientFee.fixed
                        ),
                        maxPaymentFee = networkParams.amountToPrecised(
                                recipientFee.total
                        ),
                        feeAsset = recipientFee.asset,
                        ext = FeeDataV2.FeeDataV2Ext.EmptyVersion()
                ),
                sourcePaysForDest = payRecipientFee,
                ext = PaymentFeeDataV2.PaymentFeeDataV2Ext.EmptyVersion()
        )
)

// Create a transaction
val transaction =
        TransactionBuilder(networkParams, walletInfo.accountId)
                .addOperation(Operation.OperationBody.PaymentV2(operation))
                .build()

// Sign it with current account
transaction.addSignature(account)

// Submit the transaction
api.transactions.submit(transaction.getEnvelope().toBase64()).execute()
```
>__Important notice:__ as for all operations that contains amounts for `PaymentV2` operation amounts are converted from a usual format to the network format using `networkParams.amountToPrecised()` 