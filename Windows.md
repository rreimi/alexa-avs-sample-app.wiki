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

1. Get familiar with the folders and files inside AlexaAVS, you should find:

* **alexa-avs-sample-app-master** this folder which contains the project files, all the changes that we are making through the workshop will happen inside this folder.
* **jdk-8u102-x64**, this contains the Java Virtual Machine, a set of tools to compile and build programs written in Java.
* **vlc-2.2.6** this folder contains a media player that will help us with the audio.
* **node-v8.6.0-win-x64** this contains a set of tools to run javascript code.
* **OpenSSL-Win64** this contains tools that will help us with security things.
* **apache-maven-3.5.0** which contains tools to assemble programs made in Java.
* **Sublime Text Build 3143 x64** which contains a cool text editor in case you don't have one.

2. Do a quick test to check the tools

Let's see if the tools we need are working properly:

Open a command prompt (Press [Windows Key + R] and then type cmd and then press [Enter]), we are going to type commands to check if the tools are working properly, everything you type a command you should press [Enter] key to run it and see the results.

* **Checking Java**  

Type: java -version, then press [Enter]  
You should see java version "1.8.0_102" in the first line.

* **Checking Maven**

Type: mvn -version, then press [Enter]  
You should see at the beginning: Apache Maven 3.5.0....

* **Checking Node.js**

Type: node --version, then press [Enter]  
You should see v8.6.0

* **Checking OpenSSL**

Type: openssl version, then press [Enter]  
You should see OpenSSL 0.9.8zh 14 Jan 2016

If everything is working let's move to the next step. If something's not right please ask the teachers :)

---

## 4 - Generating Self Signed Certificates

Now this is the part when we start building our Alexa, first we need to generate certificates, we need certificates to let Amazon Alexa services know who we are.

Open Sublime Text using the icon in your desktop.

1. The first file we need to edit is ssl.cnf, which contains the information OpenSSL needs to generate the certificates.

To do so:

Click File, Open, Go to: Documents > AlexaAVS > alexa-avs-sample-app-master > samples > javaclient > ssl.cnf

2. Go to line 15, and replace the word your country name by US. Then Save the file clicking File > Save

The line 15 should look like this after the change

countryName             = US                 # C=

3. Open a command prompt. (press Windows + R key then type cmd, then press [Enter])
4. We need to run the script generate.bat which is located in the folder AlexaAVS/alexa-avs-sample-app-master/samples/javaclient

So let's go to that place using the command

type: `cd C:\%userprofile%\Documents\AlexaAVS\alexa-avs-sample-app-master\samples\javaclient` [then press Enter]

Now we should be in that place, let's run the script:  

type `generate.bat` then press [Enter]  

This will start asking you for productID, type: `alexa_workshop`, then press [Enter]  
Then it will ask you for serial number, type: `123456`, then press [Enter]  
THen it will ask you for a password, just press [Enter] to skip this step.  

5. We need to tell Node where our certificates are:  

Edit the configuration file for the Node.js server. With you editor click File, then Open, then go to  Documents > AlexaAVS > alexa-avs-sample-app-master > samples > companionService, select config.js then click Open.
   * In line 17 we need to set the value of `clientId`, replace `YOUR_CLIENT_ID_HERE` with the cliendId value you see in the developer website.
   * In line 18 we need to set the value of `clientSecret`, replace `YOUR_CLIENT_SECRET_HERE` with the clientSecret value you see in the developer website.
   * In line 23 we need to set the value of `sslKey`, replace `YOUR_SSL_KEY_HERE` for    `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\server\\node.key`.
   * In line 24, we need to set the value of `sslCert`, replace `YOUR_SSL_CERT_HERE ` for `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\server\\node.crt`.
   * In line 25, we need to set the value of `sslCaCert`, replace `YOUR_SSL_CA_CERT_HERE ` for `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\ca\\ca.crt`.
   * In line 27 replace `YOUR_PRODUCT_ID_HERE` for `alexa_workshop` and replace `YOUR_SERIAL_NUMBER_HERE` for `123456`.

10. Edit the configuration file for the sample app. With you editor click File, then Open, then go to  Documents > AlexaAVS > alexa-avs-sample-app-master > samples > javaclient, select config.json then click Open.

 The configuration file is located at `{REFERENCE_IMPLEMENTATION}\samples\javaclient\config.json`.

    * Set `companionService.sslClientKeyStore` to `{REFERENCE_IMPLEMENTATION}\\samples\\javaclient\\certs\\client\\client.pkcs12`.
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
