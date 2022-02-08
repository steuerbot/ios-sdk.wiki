# Payment

When the user has finished his declaration, he gets guided through the payment and submit process within the SDK. If the declaration is free (e.g. return under 100 €), he can directly submit the declaration.

If the user has to pay, a deeplink gets triggered at some certain point. The deeplink should trigger a payment process on your side, which then, after successful payment triggers the `paymentSuccess`-Action.

The depplink gets defined by your [paymentLink](Initialization), where `submitId`, `offerId`, `botId`, `purpose`, `iban` and `refund` will be appended as query-parameters.

```
https://your-domain.com/your-link/?refund=105099&purpose=PV0711522324&iban=DE68210501700012345678&submitId=98765&offerId=61f29833a137d993740cc610&botId=237f6193-f4e9-4258-b0f5-1f428e63013a
```
**submitId**, **offerId**, **botId**: need to be passed back for referencing via the `paymentSuccess`-Action.

**purpose** is the unique OrderID for this transaction.

**iban** is the Iban, the user has to transfer the money for the Steuerbot-Service to.

**refund** is the calculated tax-refund, the user will receive.


After the user has paid via your payment-gateway, you have to call the `paymentSuccess`-Action, passing back `submitId`, `offerId`, `botId` and the price, the user has paid. This will reopen the submission-process in the SteuerbotSDK and will guide the user to submit his declaration. 
