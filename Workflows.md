## Authentication and Consent Granting Procedure
For the authentication of the user with his pension fund and the granting of consent for data access, there is a standardised process that is to be implemented by the common API applications.

To retrieve data from a pension fund, a typical common API pension app needs to implement four steps:
* Pension Fund Selection: A list of pension funds is presented, and the user picks his/her pension fund.
* Authentication: The pension fund presents a login page, and the user provides the credentials for his/her pension fund account.
* Consent Granting: The pension fund presents a page asking for the user's consent (app is allowed to access user's pension fund data), and the user grants the consent.
* Data Access: The app retrieves pension fund data and displays it to the user.

The UI flow is controlled by the app even though the UI for step 2 and 3 and implemented by the pension fund.
![consent granting UI flow](https://api-spec-dot-acrea-openpk.appspot.com/images/consent_granting.png)

The app will likely save the selected pension fund, and the granted consent is saved by the pension fund. So on subsequent uses of the app, these steps are no longer needed.

The app can optionally request a refresh token in step 2 so it can access the user's pension fund data at any time without requiring his/her presenence. Thus after the first use, step 2 can be replaced by a simpler step without user interaction.

The differences between the first and subsequent uses are shown in the table below:
| Step | First Use | Subsequent Uses |
| ---- | --------- | --------------- |
| Pension Fund Selection | The app retrieves a list of all pension funds from the directory serivce and presents it to the user. The user select his/her pension fund. | The step is skipped as the user's selection has been saved. |
| Authentication | The pension fund displays the login page and the user logs in. | The pension fund displays the login page and the user logs in. Or: The app requested a refresh token on first use. The refresh token can now be used to request an access token. |
| Consent Granting | The pension fund asks if the app may access his/her pension fund data, and the user grants it. | The step can be skipped as the granted consent has been saved by the pension fund. It is required again if the user revokes the consent. |
| Data Access | The app accesses the user's pension fund data. | The app accesses the user's pension fund data. |

