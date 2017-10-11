## On this page

1. [Prerequisites](#1---prerequisites)
2. [Get the required files](#2---get-the-required-files)
3. [Initial Setup](#3---initial-setup)
4. [Generate Self-signed Certificates](#4---generating-self-signed-certificates)
5. [Authentication Method](#5---authentication-method)
6. [Run the Sample App](#6---run-the-sample-app)
7. [Talk to Alexa](#7---talk-to-alexa)  
8. [Log Out Instructions](#8---how-to-log-out-of-the-sample-app)

---

## Overview

The following instructions will walk you through the workshop to build your own alexa in your PC.

---

## Terms of Service
By using the sample app and its dependencies, you agree to the [AVS Terms and Agreements](https://developer.amazon.com/public/solutions/alexa/alexa-voice-service/support/terms-and-agreements).

---

## 1 - Prerequisites

### a. Register for an Amazon developer account

Unless you already have one, go ahead and create a free developer account at [developer.amazon.com](https://developer.amazon.com/login.html). You should review the **AVS Terms and Agreements** [here](https://developer.amazon.com/public/solutions/alexa/alexa-voice-service/support/terms-and-agreements).

![](assets/amazon-dev-account.png)

### b. Create a device and security profile
Follow the steps [here](Create-Security-Profile) to register your product and create a security profile.

Make note of the following parameters. You'll need these in a minute or two.

* `ProductID` (also known as Device Type ID),
* `ClientID`, and
* `ClientSecret`

**Important:** Make sure your **Allowed Origins** and **Allowed Return URLs** are set under **Security Profile > Web Settings** (see [Create a device and security profile](Create-Security-Profile)):

![](assets/allowed-origins.png)

* **Allowed Origins:** https://localhost:3000  
* **Allowed Return URLs:** https://localhost:3000/authresponse

---

## 2 - Get the required files

You will find an AlexaAVS folder in your Documents folder, this folder contains old the files and tools you need to run this workshop.

## 3 - Initial setup

1. Get familiar with the folders and files, you should find:

1.1 A folder called alexa-avs-sample-app-master folder which contains the project files, all the changes that we are making through the workshop will happen inside this folder
1.2 A folder called jdk-8u102-x64, this contains the Java Virtual Machine, a set of tools to compile and build programs written in Java
1.3 A folder code vlc-2.2.6, this contains a media player that will help us with the audio
1.4 A folder called node-v8.6.0-win-x64 contains a set of tools to run javascript code
1.5 A folder called OpenSSL-Win64 contains tools that will help us with security things
1.6 A folder called apache-maven-3.5.0 which contains tools to assemble programs made in Java
1.7 A folder called Sublime Text Build 3143 x64 which contains a cool text editor in case you don't have one

2. Do a quick test to check the tools

2.1 Checking Java
2.2 Checking Maven
2.3 Checking Node.js
2.4 Checking OpenSSL
2.5 Checking VLC

If everything is working let's move to the next step. If something is not right please ask the teachers :)

---

## 4 - Generating Self Signed Certificates

Now this is the part when we start building our alexa, first we need to generate certificates, we need certificates to let Amazon Alexa services know who we are.


3. Change directories to `alexa_avs_sample-app-master > samples > javaclient` and open the file `ssl.cnf` with your favorite text editor. Replace all placeholder values that start with `YOUR_`.  
   **Note:** `countryName` must be two characters (e.g. US). If it is not two characters, certificate creation will fail. Additionally, if you will be accessing your device from any IP or DNS entry besides localhost (127.0.0.1 or 10.0.2.2), you must add the additional IP or or DNS entries to `[alt_names]`. One situation where you will need to add entries to `[alt_names]` is if you are going to authenticate using an Android or iOS companion app from a device instead of from the Android or iOS emulators on the same machine as the Node.js server and sample app.
4. Open a command prompt.
5. Change directories to `{REFERENCE_IMPLEMENTATION}\samples\javaclient`.
6. Type: `set OPENSSL_CONF={OpenSSL installation location}\bin\openssl.cfg`.
7. Run the certificate generation script: `generate.bat`.
8. During generation you will be prompted for some information (save this information -- you'll need it later):
   * When prompted for a `productID`, enter the `productID` (or Device Type ID) listed under "Device Type Info" in the [Amazon developer portal](https://developer.amazon.com/edw/home.html#/).
   * When prompted for a `serial number`, enter your product's serial number. For prototyping purposes we recommend using: 123456.
   * When prompted for a `password`, create a password (just don't forget it -- you'll need this soon). For prototyping purposes we recommend leaving password blank.
9. Edit the configuration file for the Node.js server. The configuration file is located in `{REFERENCE_IMPLEMENTATION}\samples\companionService\config.js`.
   * Set `sslKey` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\server\\node.key`.
   * Set `sslCert` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\server\\node.crt`.
   * Set `sslCaCert` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\ca\\ca.crt`.
10. Edit the configuration file for the sample app. The configuration file is located at `{REFERENCE_IMPLEMENTATION}\samples\javaclient\config.json`.
    * Set `companionApp.sslKeyStore` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\server\\jetty.pkcs12`.
    * Set `companionApp.sslKeyStorePassphrase` to the password entered in the certificate generation script.
    * Set `companionService.sslClientKeyStore` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\client\\client.pkcs12`.
    * Set `companionService.sslClientKeyStorePassphrase` to the password entered in the certificate generation script.
    * Set `companionService.sslCaCert` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\ca\\ca.crt`.

---

## 5 - Authentication Method

The following instructions will walk you through building and running the Node.js server for authentication. Looking to authenticate using a mobile app instead? See instructions for [Android](#5b---build-and-run-an-android-companion-app-authentication), and [iOS](#5c---build-and-run-an-ios-companion-app-for-authentication).

**NOTE:** The server implementation does not use persistent storage; everything is stored in memory. Therefore, if you shut down the server, you will lose your tokens.

To run the server, follow these instructions:

1. Open a command prompt.
2. Change directories to `{REFERENCE_IMPLEMENTATION}/samples/companionService`
3. To install dependencies, type: `npm install`.
4. In a web browser, visit the [Login with Amazon developer portal](https://developer.amazon.com/lwa/sp/overview.html).
5. Near the top of the page, select your security profile from the drop down menu and click **Confirm**.
6. Enter a privacy policy URL beginning with `http://` or `https://`. For this example, you can enter a fake URL such as `http://example.com`. Optionally, you can choose to upload an image, which will be shown on the Login with Amazon consent page. Click **Save**.
7. Next to **Security Profile**, click **Show Client ID and Client Secret**. This will display your client ID and client secret. Save these values.
8. In your favorite text editor, open `{REFERENCE_IMPLEMENTATION}/samples/companionService/config.js` and edit the following values:
   * `clientId`: Paste in your client ID as a string.
   * `clientSecret`: Paste in your client secret as a string.
   * `products`: The products object consists of a key that should be the same as the product ID (also referred to as **Device Type ID**) that you set up in the developer portal and an array of unique product identifiers. For this project, the array should be a single value, and match the serial number you entered while [generating certificates]().
9. Save the `config.js`.
10. From your command prompt, run the following: `npm start`.

The server is running. You are now ready to run the sample app. Skip to - "[6 - Run the sample app](#6---run-the-sample-app)".

---

## 6 - Run the sample app

Now that you've set up your companion site (server)/companion app for authentication you're ready to run the sample app.

1. In your favorite text editor, open `{REFERENCE_IMPLEMENTATION}/samples/javaclient/config.json` and edit the following values:

    `productId`: Enter my_device as a string.
    `dsn`: Enter the same alphanumeric string that you entered for the unique product identifier in the products object in the server's config.js as a string. For example, use 123456.
    `provisioningMethod`: If you want to use either the Android or iOS sample app, enter `companionApp`. Otherwise, enter `companionService`.

2. Save the config.json.
3. In that same text editor, open `{REFERENCE_IMPLEMENTATION}/samples/javaclient/pom.xml` and locate `{alpn-boot.version}xxx{/alpn-boot.version}`. Confirm that the ALPN version matches your JDK version, the value should be 8.1.9.v20160720. You can also use the table located [here](http://www.eclipse.org/jetty/documentation/current/alpn-chapter.html#alpn-versions). If the versions match no further action is necessary. If the versions do not match, update the `pom.xml` file with the correct ALPN version.  
   **IMPORTANT**: If your JDK version is newer than what's listed in the table, please use the latest ALPN version listed.  
4. Open a command prompt.
5. Change directories to `{REFERENCE_IMPLEMENTATION}/samples/javaclient`
6. Run `mvn validate` to ensure the project is correct and that all necessary information is available.
7. Run `mvn install` to download dependencies and build the sample app.
8. Run `mvn exec:exec` to run the sample app.

### 6 - Node.js

If your provisioning method is `companionService`, follow these instructions:

* A window should pop up with a message that says something similar to *Please register your device by visiting the following website on any system and following the instructions: https://localhost:3000/provision/d340f629bd685deeff28a917*. Don't press **OK** until you've obtained your tokens.
* Copy the URL from the popup window and paste it into a web browser. In this example, the URL to copy and paste is `https://localhost:3000/provision/d340f629bd685deeff28a917`. Note that, due to the use of a self-signed certificate, you will see a warning about an insecure website. This is expected. It is safe to ignore the warnings during testing.
* You will be taken to a Login with Amazon web page.
* Enter your Amazon credentials.
* You will be redirected to a URL beginning with https://localhost:3000/authresponse followed by a query string. The body of the web page will say device tokens ready.
* Return to the Java application and press **OK**. The sample app is now ready to accept requests.

You're now ready to talk to Alexa. Go to "[Step 7 - Talk to Alexa](#7---talk-to-alexa)".

---

## 7 - Talk to Alexa

1. Click once on the **Start Listening** button, after releasing the click, wait for the audio cue before you begin to speak. It may take a second or two for the connection to be made before you hear the audio cue.  
2. Once you hear the audio cue, say **What's the weather in Seattle?** and wait. Alexa will send a [`StopCapture`](test) directive to the client when your intent is recognized. Then you will hear Alexa's response, which should be the current weather report for Seattle.   
3. Click the **Start Listening** button and wait for the audio cue. Once you hear the cue, say **"Set a timer for 5 seconds"** and wait. You should receive a response from Alexa, which should be **"5 seconds starting now."** When 5 seconds have elapsed, the timer will go off. To stop the timer, press the **play/pause** button directly below **Start Listening**.
4. The **previous**, **play/pause**, and **next** buttons demonstrate music button events. Music button events allow you to initiate changes in the playback stream without having to speak to Alexa. For example, you can press the **play/pause** button to pause and restart a track of music. To demonstrate the **play/pause** button, you can speak the following command: **Play DC101 on iHeartRadio**, then press the **play/pause** button. The music will pause in response to the button press. Press the **play/pause** button again to restart the music.

---

## 8 - How to Log Out of the Sample App  

See [Sample App Log Out Instructions](Sample-App-Log-Out-Instructions).
