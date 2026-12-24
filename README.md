# Examples for Sendbird Calls
![Platform](https://img.shields.io/badge/platform-javascript-orange.svg)
![Languages](https://img.shields.io/badge/language-javascript-orange.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/sendbird/quickstart-calls-ios/blob/develop/LICENSE.md)

## Introduction
SendBird provides `SendBirdCall` framework for your app enabling real-time `voice and video calls` between your users. This sample introduces an applications based on `SendBirdCall`.

## Prerequisites
- Node
- npm (or yarn)
- Modern browser, supporting WebRTC APIs.

## Creating a SendBird application
1. Login or Sign-up for an account at [dashboard](https://dashboard.sendbird.com/).
2. Create or select an application on the SendBird Dashboard.
3. Note the `Application ID` for future reference.
4. [Contact sales](https://sendbird.com/contact-sales) to get the `Calls` menu enabled in the dashboard. (Self-serve coming soon.)

## Create test users and access tokens
The samples log in with a user ID and an access token. Use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x), to create two test users with an access token. In `sendbird setup`, select the application you use for the samples and save it as the default.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird chat user create --user-id sample-user-1 --nickname "Sample User 1" --profile-url "" --issue-access-token true --secret-output ~/sample-user-1.json --yes
sendbird chat user create --user-id sample-user-2 --nickname "Sample User 2" --profile-url "" --issue-access-token true --secret-output ~/sample-user-2.json --yes
```

Each command saves the user to a new file in your home directory. Open the file, and use the `access_token` value to log in.

To get a token for an existing user, run the following command. It replaces the user's current token. The output file must not exist yet, so use a new file name each time.

```bash
sendbird chat user token issue --id USER_ID --secret-output ~/USER_ID-token.json --yes
```

Use one user as the caller and the other as the callee. The samples keep the access token only in memory, so enter it again each time you reload the page or open another sample. Don't put an access token in source code or URLs.

## Installing and running the sample application
1\. Clone this repository 
```shell script
$ git clone git@github.com:sendbird/examples-calls-javascript.git
```
2\. Install dependencies
```shell script
$ cd examples-calls-javascript
$ npm install
```
3\. Start sample app
```shell script
$ npm start
```
4\. If two devices are available, repeat these steps to install the sample application on both the primary device and the secondary device.

## Samples

### [BaseExample](https://github.com/sendbird/examples-calls-javascript/tree/master/base-example)
`BaseExample` The example contains simple implementation of making and receiving a DirectCall. 

### [AudioOnlyCall](https://github.com/sendbird/examples-calls-javascript/tree/master/audio-call)
`AudioOnlyCall` The example contains simple implementation of making and receiving audio-only type call. 

### [AutoAcceptCall](https://github.com/sendbird/examples-calls-javascript/tree/master/auto-accept-call)
`AutoAcceptCall` The example contains simple implementation of auto accepting a call. 

### [AutoDeclineCall](https://github.com/sendbird/examples-calls-javascript/tree/master/auto-decline-call)
`AutoDeclineCall` The example contains simple implementation of auto declining a call. 

### [LocalRecording](https://github.com/sendbird/examples-calls-javascript/tree/master/local-recording)
`LocalRecording` The example contains simple implementation of local recording during a call.

### [ScreenCapture](https://github.com/sendbird/examples-calls-javascript/tree/master/screen-capture)
`ScreenCapture` The example contains an implementation of capturing local and remote video view during a call.

### [ScreenShare](https://github.com/sendbird/examples-calls-javascript/tree/master/screen-share)
`ScreenShare` The example contains an implementation of screen sharing during a call.

## Reference
[SendBird Calls JS SDK Readme](https://github.com/sendbird/sendbird-calls-javascript/blob/master/README.md)
