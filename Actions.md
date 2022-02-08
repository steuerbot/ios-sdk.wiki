# Actions

Actions can be triggered while initializing the SDK, or at runtime by calling following function:

```swift
framework.triggerAction(action: .taxYear(2018))
```

## Supported Actions are:

#### PaymentSuccessAction

Completes the [payment](Payment) process:
```swift
.paymentSuccess(price: 999, submitId: "98765", offerId: "61f29833a137d993740cc610", botId: "237f6193-f4e9-4258-b0f5-1f428e63013a")
```
You are getting `submitId`, `offerId` and `botId` passed as parameters with the `paymentLink`. `price` is the price, the user payed to you for the service. `price` is in ct.

#### TaxYearAction

Jump to a specific tax year:

```swift
.taxYear(2021)
```

#### SupportAction

Jump to support screen:

```swift
.supportAction
```

#### VastAction

Jump to screen with prefilled tax declaration feature:

```swift
.vast
```

# Deeplinks

Deeplinks can be triggered while initializing the SDK, or at runtime by calling following function:

```swift
framework.triggerDeeplink(url: "https://app.steuerbot.com/steuerjahr-2020")
```

## Supported Deeplinks are:

#### TaxYearDeeplink

Jump to a specific tax year:

```
https://app.steuerbot.com/steuerjahr-XXXX
```
```
/steuerjahr-XXXX
```

#### SupportDeeplink

Jump to support screen:

```
https://app.steuerbot.com/support
```
```
/support
```

#### VastDeeplink

Jump to screen with prefilled tax declaration feature:

```
https://app.steuerbot.com/vorausgefuellte-steuererklaerung
```
```
/vorausgefuellte-steuererklaerung
```