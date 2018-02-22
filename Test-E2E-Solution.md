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

Following is the sample log:

    pi@raspberrypi:~/iotapp/secure-bootstrap-sms/iot-device-app $ node app.js 
    [2018/02/22 07:36:45.965] [LOG]   ********Send Auth request:  initial request
    [2018/02/22 07:36:45.986] [LOG]   Auth request details [url =  https://52b95e8f.ngrok.io/auth , payload =  { clientId: 'AER000000XXXXXXX',
      state: '124347d7-ab3d-4358-ac12-228306cf30fa',
      response_type: 'code' } , headers =  undefined ]
    [2018/02/22 07:36:50.823] [LOG]   ********Auth Response: Unauthorized. Wait for SMS...
    [2018/02/22 07:36:56.536] [LOG]   Received sms  { smsc: '+1408XXXXXXX',
      date: 2018-02-22T07:36:51.000Z,
      coding: 'Default GSM alphabet (no compression)',
      remote: '+1408XXXXXXX',
      status: 'UnRead',
      content: 'NzBjZGM0OWEtMmM0ZS00MjM1LWFjNDAtZDliMjJmZmFiMWZk:124347d7-ab3d-4358-ac12-228306cf30fa' }
    [2018/02/22 07:36:56.539] [LOG]   ********Send Auth request:  with token from server
    [2018/02/22 07:36:56.540] [LOG]   Auth request details [url =  https://52b95e8f.ngrok.io/auth , payload =  { clientId: 'AER000000XXXXXXX',
      state: '124347d7-ab3d-4358-ac12-228306cf30fa',
      response_type: 'code' } , headers =  { Authorization: 'NzBjZGM0OWEtMmM0ZS00MjM1LWFjNDAtZDliMjJmZmFiMWZk' } ]
    [2018/02/22 07:37:01.141] [LOG]   ********Auth response: OK. Data =  { clientSecret: 'ZjliOGI5ODUtZTBjNi00OTcyLThiYTMtNzExOTY0YTA2ZWJm' }
    [2018/02/22 07:37:01.143] [LOG]   ********Send Token request
    [2018/02/22 07:37:01.145] [LOG]   Token request details [url =  https://52b95e8f.ngrok.io/token , payload =  { clientId:     'AER000000XXXXXXX',
      clientSecret: 'ZjliOGI5ODUtZTBjNi00OTcyLThiYTMtNzExOTY0YTA2ZWJm',
      grant_type: 'client_credentials' } ]
    [2018/02/22 07:37:05.945] [LOG]   ********Token response: OK. Data =  { access_token:     'eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.XXXXXXXXXXXXXXXXXX.t1pjgyqIPLS9Ot7rB7LBmkSgcZUSIp367l3PjbgkYk09H6dDdPopFUCkosYPdHj4PWGRAVkL7OsQnA7LgzFJUkJgJfOEggxp-tvZnU0MeohDmBZeUlHmvF3xM0_hFZwTnSmfxJQxNXZUvFYFcoJ5brpj1G1AE_REHnB3qnLzS-ji9wzwy-Ohi6RZ9pbtIhNH6uOPAj2xa9qLazIAiD6yrmeC4XsRGX7yxNFD2dwMFNi6lQx7vwS3cIvH0BNcthIlkocH8xFy5PNW6RtNh29M4Mc_5Lr0q-Pwx-    _qiUqaZdwrc1H2LgVlbevAZxe1yAHa4-p25wzpPN4OpAcUbbs6cA',
      token_type: 'bearer',
      expires_in: 3600 }
    [2018/02/22 07:37:06.403] [LOG]   ********Connect to MQTT: endpoint:  mqtts://mqtt.googleapis.com:8883
    [2018/02/22 07:37:08.726] [LOG]   ********Connected to MQTT Packet {
      cmd: 'connack',
      retain: false,
      qos: 0,
      dup: false,
      length: 2,
      topic: null,
      payload: null,
      sessionPresent: false,
      returnCode: 0 }
    [2018/02/22 07:37:08.732] [LOG]   ********MQTT: Publishing state on topic topic /devices/AER000000XXXXXXX/state, message {"state":"online","ts":1519285028731,"deviceId":"AER000000XXXXXXX"}
    [2018/02/22 07:37:08.739] [LOG]   ********MQTT: Published state successfully. Check Google console.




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