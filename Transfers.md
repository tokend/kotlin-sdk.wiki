**If you are not familiar with transfers in TokenD it is recommended to read a [guide from the Knowledge base](https://tokend.gitbook.io/knowledge-base/guides/transfer)**

***

## Getting recipient's account ID

Technically transfer recipient is defined by the account ID. However for better usability in your client app you can ask user to enter recipient's email and then get the account ID under the hood:

```kotlin
val email = "recipient@mail.com"
val accountId = signedApi.identities.get(
        IdentitiesPageParams(email)
)
        .execute()
        .get()
        .items
        .firstOrNull() 
        ?.address
        ?: throw IllegalArgumentException("There is no user with such email")
```

## Fees
To perform a transfer you have to load sender's (outgoing) and recipient's (incoming) fees:

```kotlin
val accountId = walletInfo.accountId
val senderFee = signedApi.v3.fees.getCalculatedFee(
        accountId,
        FeeCalculationParams(
                asset,
                FeeType.PAYMENT_FEE,
                PaymentFeeType.OUTGOING,
                amount
        )
).execute().get()

val recipientAccountId = getRecipientAccountId() // Entered by user or obtained by email.
val recipientFee = signedApi.v3.fees.getCalculatedFee(
        recipientAccountId,
        FeeCalculationParams(
                asset,
                FeeType.PAYMENT_FEE,
                PaymentFeeType.INCOMING,
                amount
        )
).execute().get()
```

## Transaction

To submit a transfer you have to send a transaction with [`Payment` operation](https://tokend.gitbook.io/knowledge-base/technical-details/operations/payment):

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
val operation = SimplePaymentOp(
        sourceBalanceId = sourceBalanceId,
        destAccountId = recipientAccountId,
        amount = netParams.amountToPrecised(amount),
        subject = "Sample payment subject",
        feeData = PaymentFeeData(
                sourceFee = Fee(
                        fixed = netParams.amountToPrecised(
                                senderFee.fixed
                        ),
                        percent = netParams.amountToPrecised(
                                senderFee.percent
                        ),
                        ext = Fee.FeeExt.EmptyVersion()
                ),
                destinationFee = Fee(
                        fixed = netParams.amountToPrecised(
                                recipientFee.fixed
                        ),
                        percent = netParams.amountToPrecised(
                                recipientFee.percent
                        ),
                        ext = Fee.FeeExt.EmptyVersion()
                ),
                sourcePaysForDest = payRecipientFee,
                ext = PaymentFeeData.PaymentFeeDataExt.EmptyVersion()
        )
)

// Create a transaction
val transaction =
        TransactionBuilder(networkParams, walletInfo.accountId)
                .addOperation(Operation.OperationBody.Payment(operation))
                .build()

// Sign it with current account
transaction.addSignature(account)

// Submit the transaction
api.transactions.submit(transaction).execute()
```
>__Important notice:__ as for all operations that contains amounts for `Payment` operation amounts are converted from a usual format to the network format using `networkParams.amountToPrecised()` 