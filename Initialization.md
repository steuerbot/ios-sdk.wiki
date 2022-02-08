# Initialization
## Basic Initialization:

Example:
```swift
import Steuerbot
...
let user = User(email: "hello@steuerbot.com", forename: "John", surname: "Doe")
let framework = SteuerbotSDK(partnerId: "your-partner-id", token: "your-user-token", user: user)

let controller = UIViewController()
controller.view = framework.getView()
self.present(controller, animated: true, completion: nil)
```

## Advanced Initialization Parameters:

### SteuerbotSDK:

| Property  | Value | Required | Notes |
|:---|:---|:---|:---|
| debug  | Bool | false | `false` is default |
| partnerID  | String | true | Your personal ID, provided by [Steuerbot](mailto:marc@steuerbot.com) |
| partnerName  | String | true | The Name of your Company/App |
| token | String | true | TODO |
| user | [User](#User) | true | If the provided mail address is already in use, error will be thrown.|
| [paymentLink](Payment) | String | true | Will be opened/called, when the user triggers payment. Should initiate the payment process in your app. |
| backButtonLink | String | false | Link will be opened/called, when the user presses the back button on the SDKs home screen.|
| apiUrl | String | false |  |
| language | .german, .english | false | `.german` is the default |
| [lightTheme](Theming) | String | false | If only one theme is provided, the provided theme will be used in dark and in light mode. |
| [darkTheme](Theming) | String | false | If only one theme is provided, the provided theme will be used in dark and in light mode. |
| [action](Actions) | .vast, .support, .taxYear(Int) | false | Provided actions will trigger a (navigation) action when the SDK is initialized. Additionally actions can be triggered at [runtime](Actions). |
| [deeplink](Actions) | String | false | Provided deeplinks will trigger a (navigation) action when the SDK is initialized. Additionally deeploinks can be triggered at [runtime](Actions). Using `actions` is the prefered way to trigger actions. |
### <a name="User"></a>User

| Property  | Value | Required | Notes |
|:---|:---|:---|:---|
| email | String | true |  |
| forename | String | true | |
| surname | String | false |  |
| taxId | String | false |  |
| iban | String | false |  |
| birthdate | String | false | ISO 8601: YYYY-MM-DD |
| gender | .male, .female, .other | false |  |
| address | [Address](#Address) | false |  |
| phoneNumber | String | false |  |

### <a name="Address"></a>Address

| Property  | Value | Required | Notes |
|:---|:---|:---|:---|
| street | String | true |  |
| number | Int | true | leading number-part/digits only; rest goes into `numberAddition` |
| zip | String | true |  |
| city | String | true |  |
| state | String | true | usually short-form of state, for example BW, BY, NRW, |
| country | String | true | Country code, "DE" for Germany |
| countryLong | String | true | Full Country name |
| latitude | Double | false |  |
| longitude | Double | false |  |
| numberAddition | String | false | for example "/1", "a", "-2" |
| supplement | String | false | for example apartment, building, floor |
