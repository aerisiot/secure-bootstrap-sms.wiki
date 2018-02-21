The Google IoT Core service is still in beta and has limited documentation. Nevertheless the documentation is sufficient to get started.

## Setup Google Cloud Platform project, registry and device

1. Sign up for the Google Cloud Platform (GCP).
1. Login and go to Google console and create a new project. Projects in GCP are the basis for creating, enabling and using services. This include APIs, billing etc. Follow [this](https://cloud.google.com/resource-manager/docs/creating-managing-projects) link to understand the concept and to create a new project.
1. Enable IoT Core API for the new project. Follow [this](https://cloud.google.com/endpoints/docs/frameworks/enable-api) link to understand the steps.
1. Generate key pair. This will be used while registering device in next step. Follow [this](https://cloud.google.com/iot/docs/how-tos/credentials/keys) link to understand the steps. 
1. Create device registry under the newly created project and register a new device. Use the "Device Profile ID" from previous step as the "Device ID". A better alternative would be use say IMEI or MAC address of the device so that you don't need to configure anything specific in the device. For simplicity we will use the "Device Profile ID". Follow [this](https://cloud.google.com/iot/docs/how-tos/devices) link to understand the steps.

Note: Keep the private key generated in step#4 securely. Use the public key while registering the device in registry in step#5. The private key will be used in next section.

***
[>>>Connect device](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Connect-device)