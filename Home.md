# ca-pusher

## overview of entire application
A mobile app that will receive push notifications when there is heavy usage on the energy grid that allows people (users of the grid) to respond to this by reducing the amount of energy they currently using if possible.

The backend for this app is cloud native and serverless. We are using a Lambda function to poll an API for data that returns alerts for the Denver, Colorado USA area. The Lambda function is triggered by an AWS Eventbridge event bus scheduled to trigger every hour and subsequently publishes a message to AWS SNS with the alert message and title.

Another Lambda is invoked by this SNS message and pushes a notification out to the users using AWS Pinpoint. The push notification functionality uses AWS Amplify and Amazon Pinpoint, using a React Native client.

## overview of this repo
This repo contains the code for the downstream Lambda the receives the SNS message and sends push notifications to the mobile frontend.

### test sending an APNS push notification
you need 3 pieces of information:
* the device token: goes in this lambda in the push.ts file in the `recipient.token` property. This token comes from the APNS and is a combination of the device and app running on the device.
* bundle ID
* and a p12 certificate
