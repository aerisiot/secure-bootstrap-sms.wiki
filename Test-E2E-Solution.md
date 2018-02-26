The E2E setup now looks something like the following:

![Secure Bootstrap](https://github.com/aerisiot/secure-bootstrap-sms/blob/master/images/sms-bootstrap.png)

## Running the oauth service

The oauth service should already be running and you should have the HTTPS ngrok URL with you. It will look something like "https://54a5e4ce.ngrok.io". Note the URL will change every time you restart ngrok on your machine. So a better solution is always to use a load balancer and run your service in the cloud.

The oauth service prints detailed logs on the console. For example:

    [2018/02/21 23:55:24.975] [LOG]   ********Received AUTH request  { clientId: 'AER000000XXXXXXX',
      state: '9299019b-d0a4-4454-88c4-eef09f96b87c',
      response_type: 'code' } { 'content-type': 'application/json;charset=utf-8',
      'user-agent': 'axios/0.17.1',
      'content-length': '101',
      host: '52b95e8f.ngrok.io',
      connection: 'close',
      'x-forwarded-proto': 'https',
      'x-forwarded-for': '216.3.13.101' }
    [2018/02/21 23:55:24.978] [LOG]   ********Sending token  NzExMWZiMzktM2Q1ZS00ZjgxLWI1MjctODQ4OWQyMGE3YTZj  by SMS
    [2018/02/21 23:55:24.978] [LOG]   getNetworkStatus URL = /devices/network/details?    accountID=XXXXXXX&deviceProfileId=AER000000XXXXXXX&email=XXXXXXX&apiKey=XXXXXXX&_=1519286124978
    [2018/02/21 23:55:24.979] [LOG]   ********Auth Failed: Unauthorized
    [2018/02/21 23:55:25.830] [LOG]   ********Sent SMS. MessageID =  /000f2348-8e23-1dd4-475b-1fa85a54a300
    [2018/02/21 23:55:35.681] [LOG]   ********Received AUTH request  { clientId: 'AER000000XXXXXXX',
      state: '9299019b-d0a4-4454-88c4-eef09f96b87c',
      response_type: 'code' } { accept: 'application/json, text/plain, */*',
      'content-type': 'application/json;charset=utf-8',
      authorization: 'NzExMWZiMzktM2Q1ZS00ZjgxLWI1MjctODQ4OWQyMGE3YTZj',
      'user-agent': 'axios/0.17.1',
      'content-length': '101',
      host: '52b95e8f.ngrok.io',
      connection: 'close',
      'x-forwarded-proto': 'https',
      'x-forwarded-for': '216.3.13.101' }
    [2018/02/21 23:55:35.682] [LOG]   ********Auth successful. Returning clientSecret to obtain access_token { clientSecret: 'N2ExMmQ3ZmYtMTI5MC00OGI5LWIxNGYtZTJjODIyNWQ3ZDdj' }
    [2018/02/21 23:55:40.131] [LOG]   ********Received Token Request  { clientId: 'AER000000XXXXXXX',
      clientSecret: 'N2ExMmQ3ZmYtMTI5MC00OGI5LWIxNGYtZTJjODIyNWQ3ZDdj',
      grant_type: 'client_credentials' } { accept: 'application/json, text/plain, */*',
      'content-type': 'application/json;charset=utf-8',
      'user-agent': 'axios/0.17.1',
      'content-length': '131',
      host: '52b95e8f.ngrok.io',
      connection: 'close',
      'x-forwarded-proto': 'https',
      'x-forwarded-for': '216.3.13.101' }
    [2018/02/21 23:55:40.135] [LOG]   ********Token response =  { access_token:     'eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.XXXXXXXXXXXXXX.LRKHCnHZhCQRDK0yioXPsFoSzfRInac47U-YJ74pPZEKiCMecpkQMBEfxVhEh8doFBGI-o198KTFEluw8klxPMZZMlEOno-VGwqhoosyq_NGV6qPEij8kizrFZD0CgI3e4XDEQ-NczOapp2zcgBkd3PnLuwszTr6aqBKvooeNiKaBPaIjBPBlA4nPnyr-6u582bfIfJcJ00cSLERvUWbfPO7OX1al2Vg_F0tv0Y1B23wptHd2or2nnfRx66q_XceWN8aXsrmBslwwcPE93fPZjcPoa9Fbr55bsyai9fcwT4_xfNtaWUT00ftF0ecxp-q2SdhC9zZnQt35VPaMGoUHA',
      token_type: 'bearer',
      expires_in: 3600 }




## Running the software on the device

Running the software on Pi is easy as we have already done all the tools setup. Just fetch the code (with use of 'git' to clone from github or scp to Pi), make a couple of config changes and run

$> cd iot-device-app

$> #edit appConfig.json. 
* Specifically replace "http://localhost:3000" in authUrl and tokenUrl with the ngrok endpoint
* Update the deviceId value to the value obtained in [Register device](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Register-device) step

$> node app.js

Here is a sample output:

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




The application on the device should successfully authenticate with the oauth service and use the JWT token returned by the service to authenticate to Google IoT Core MQTT API. You should be able to verify successful authentication and publish on state topic by checking the device "Latest activity" and "Configuration and state history" on Google Console for IoT Core. For example:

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