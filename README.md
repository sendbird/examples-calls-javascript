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

## Creating test users
1. In the SendBird dashboard, navigate to the `Users` menu.
2. Create at least two new users, one that will be the `caller`, and one that will be the `callee`.
3. Note the `User ID` of each user for future reference.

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

## Build with Claude Code or Codex

The [Sendbird Client Plugin](https://tools.docs.sendbird.com/plugins/client) is Sendbird's official plugin for Claude Code and Codex. It adds Sendbird Chat, UIKit, and Calls (1-to-1 voice and video calls) to iOS, Android, React, and React Native apps, writing code from Sendbird documentation and the Sendbird SDK installed in your project. Its source is at [sendbird/sendbird-client-plugin](https://github.com/sendbird/sendbird-client-plugin).

The [Sendbird CLI plugin](https://tools.docs.sendbird.com/plugins/cli) signs you in to Sendbird and manages your apps, users, and channels, and the Client Plugin can take the App ID from the app you choose there. The CLI plugin needs Node.js 22.23.4 or a later 22.x release, or 24.22.1 or a later 24.x release, and its setup installs the Sendbird CLI with npm if it is missing.

In Claude Code:

```bash
claude plugin marketplace add sendbird/sendbird-plugins
claude plugin install sendbird-client@sendbird
claude plugin install sendbird-cli@sendbird
```

Open this sample's folder in a new session and run `/sendbird-cli:sendbird-setup` to sign in and choose your app. Then ask for a feature, for example "explain the error code a call failed with".

In Codex:

```bash
codex plugin marketplace add sendbird/sendbird-plugins
codex plugin add sendbird-client@sendbird
codex plugin add sendbird-cli@sendbird
```

Start a new session. When Codex shows **Hooks need review**, choose **Review hooks**, check what each hook runs, and press `t` to trust them. Then call `$sendbird-cli:sendbird-setup` in this sample's folder to sign in and choose your app, and ask for a feature, for example "explain the error code a call failed with".

The Client Plugin runs local shell scripts as hooks. Review [What runs on your machine](https://github.com/sendbird/sendbird-client-plugin#what-runs-on-your-machine) before installing.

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
