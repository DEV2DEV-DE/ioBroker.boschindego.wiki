## Fetch authentication code
Follow these steps to fetch the authentication code. This code is needed to connect an instance with the Bosch Indego cloud.

The instance automatically refreshes its token as long as the instance is running.

* Navigate to the [SingleKey login page](https://prodindego.b2clogin.com/prodindego.onmicrosoft.com/b2c_1a_signup_signin/oauth2/v2.0/authorize?redirect_uri=com.bosch.indegoconnect://login&client_id=65bb8c9d-1070-4fb4-aa95-853618acc876&response_type=code&scope=openid%20offline_access%20https://prodindego.onmicrosoft.com/indego-mobile-api/Indego.Mower.User)

* Activate the developer tools in the browser (by pressing F12)

* Proceed with login<br>
The adapter will not get any knowledge of your username/password!

* Copy the code from the developer tools (use 'Payload' from 'Network' tab)<br>
![image](https://github.com/DEV2DEV-DE/ioBroker.boschindego/assets/95883579/e235711a-89f1-420b-85ab-94f7152304a7)

* Paste this code in the settings page and enter the serial number of your mower