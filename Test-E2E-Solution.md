The E2E setup now looks something like following:

![Secure Bootstrap](https://github.com/aerisiot/secure-bootstrap-sms/blob/master/images/sms-bootstrap.png)

## Running the oauth service

The oauth service should already be running and you should have the HTTPS ngrok URL with you. It will look something like "https://54a5e4ce.ngrok.io". Note the URL will change everytime you restart ngrok on your machine. So a better solution is always to use a loadbalancer and run your service in cloud.

The oauth service prints detailed logs on console.

## Running the software on device

Running the software on Pi is easy as we have already done all the tools setup. Just fetch the code (with use git to clone from github or scp to Pi), make couple of config changes and run

$> cd iot-device-app

$> #edit appConfig.json. 
* Specifically replace "http://localhost:3000" in authUrl and tokenUrl the ngrok endpoint.
* Update the deviceId value to the value obtained in [Register device](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Register-device) step.

$> node app.js


The application on device should successfully authenticate with the oauth service and use the JWT token returned by the service to authenticate to Google IoT Core MQTT API. You should be able to verify successful authentication and publish on state topic by checking the device "Latest activity" and "Configuration and state history" on Google Console for IoT Core. For eg:

    Latest activity
    Heartbeat (MQTT only)	
    Feb 18, 2018, 10:58:31 PM
    Telemetry event received	
    —
    Device state event received	
    Feb 19, 2018, 6:45:47 AM
    Config sent	
    —
    Config ACK (MQTT only)	
    —
    Error	
     Feb 18, 2018, 10:50:58 PM


The application on the device can now easily be extended to do more useful things like reporting some sensor events.

***
[>>>Conclusion](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Conclusion)