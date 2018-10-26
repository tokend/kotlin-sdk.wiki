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
)


val recipientAccountId = getRecipientAccountId()
val recipientFee = signedApi.fees.getByType(
                FeeType.PAYMENT_FEE.value,
                FeeParams(
                        asset,
                        accountId,
                        amount,
                        PaymentFeeType.INCOMING.value
                )
)
```
> __Important notice:__ Sender's fee is not necessarily paid in the transferring asset. For example, for transferring 10 bananas (BNN) you may be charged for 1 dollar (USD). Keep it in mind if you want to implement client-side amount validation.

## Transaction

To submit a transfer you have to send a transaction with [`PaymentV2` operation](https://tokend.gitbook.io/knowledge-base/technical-details/operations/payment):

```kotlin
```