# What Problem We Are Solving

IoT applications on devices need credentials/secrets to access the services in the cloud. These services are generally accessible via interfaces like HTTP, MQTT, WebSockets, etc. The process of getting the credentials/secrets to the application on the device to enable it to securely connect to the cloud services is called "Bootstrapping".

There are various way to bootstrap the device application but either they offer weak security or they are expensive to implement. Hence, there is a need for a solution that is secure by design, scalable, easy to manage and cost effective for large deployments.

So the problem at hand is to implement a secure device application bootstrap solution.

# How We Are Solving It

1. One of the simplest ways to bootstrap applications is to include secrets in the binary at the time of build. All instances of device get the same credential. While this makes the process simple, breaking into one device leads to security compromise of the entire population of devices.
1. A slightly better option is to generate a different credential for each instance but still include them in the binary. This improves the overall security but breaking one device can still provide enough insight to the hacker to guess credentials for a large population of devices.
1. A slight improvement over #2 is to implement an algorithm in the device application that is known to the service in the cloud. The algorithm is used to encode and encrypt the credentials in a certain way when sending them over the wire. This makes hacking a little difficult but still breaking one device makes this approach the same as #2.
1. Many large OEMs resort to Public Key Infrastructure (PKI) along with highly-controlled manufacturing process to implement a highly-secure end-to-end solution. This solution requires hardware security modules to securely store keys and certificates. While this solution provide end-to-end security that is almost impossible to break, the solution itself is expensive and may not be feasible for all devices, applications and use cases.

In this project we demonstrate how the existing security of Cellular infrastructure could be leveraged to implement a secure, cost-effective application bootstrap solution. The solution uses AerPort (Aeris Connectivity Management Platform) APIs to implement a 2FA over SMS to securely bootstrap the device application. The solution can be augmented with additional connectivity parameters to improve the security.

The project uses Google IoT Core to demonstrate the end-to-end solution and includes both client and server-side code.

# What We Need For This Project

Main Components

* Raspberry Pi 3 Model B
* Huawei E372 Modem
* Aeris NEO 2G/3G SIM card
* Google Cloud account with access to Google IoT Core MQTT interface

***

[>>>Introduction](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Introduction)