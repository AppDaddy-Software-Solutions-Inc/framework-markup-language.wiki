# Overview
This guide will have get FML engine running and setup to process user requests from all devices / platforms. We will walk through configuring the backend and then you can test it out using any/all of your favorite platforms. Afterwards you will be able to create your [first template](./First-Template) using FML on the application frontend.  

### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Download the FML Server](#download-the-fml-server)
- [Configure the Backend for FML](#configure-the-backend-for-fml)
- [Run the application](#run-the-application)
  - [Web](#web)
  - [Mobile](#mobile)
    - [Android](#android)
    - [iOS](#ios)
  - [Desktop](#desktop)
    - [Windows](#windows)
    - [MacOS](#macos)
    - [Offline Desktop Application](#offline-desktop-application)
- [Conclusion](#conclusion)
- [Whats next?](#whats-next)


A few precursory notes: 

> If you want to try FML without using a backend server you can download our [Offline Desktop Application](#offline-desktop-application) to use with templates stored locally. 

> This guide will cover the basics of getting an FML application running from scratch using a pre-compiled version. If you are looking to modify and [compile your own version](./Compile-your-own-version) complete that first and then proceed through this guide.

# Download the FML Server
The FML Server is already pre-compiled for simplicity, move the contents to the root directory of the web server.

The server contains the web backend engine and the [configuration file](./Backend-server-configuration) used for all of our platforms.

# Configure the Backend for FML
For this guide we are going to do the 2 basic requirements to get a functioning backend for FML applications.

The `config.xml` is the file that provides all (except offline desktop) application platforms with the initial values they need to run, it must be served from root of address, ex: `https://fml.dev/config.xml`. **Ensure that `config.xml` has read access** then we're going to open and modify the `HOME_PAGE` value. 

When a user first connects to your application the `HOME_PAGE` is the template file they will be served, you can place the file anywhere within the root and ensure it has read access. Alternatively you can create an api to serve it from a end-point you choose. For fml.dev our home template is called `home.xml` and it sits under `assets/templates`, so our configured `HOME_PAGE` is set to `value="assets/templates/home.xml"`. It must be a relative path from the root of the server (root>assets>templates>home.xml).

We also recommend customizing the `APPLICATION_NAME` :)

> If you want more information about the configuration file [click here](./Backend-server-configuration)

# Run the application
## Web
Enter the address of your web server, it will run the application in the browser on any device.

## Mobile
### Android
You can download the apk from our website [here](https://fml.dev/downloads/fml.apk) or download our Android application from the [Play Store](https://play.google.com/store/apps/details?id=co.appdaddy.fml&hl=en&gl=US) and from the portal you can input the backend server address.
### iOS
Without compiling the code the only option for iOS devices is to download our iOS application from the [App Store](https://apps.apple.com/ca/app/flutter-markup-language/id1629916140) and then from the portal you can input the backend server address.

## Desktop
### Windows
You can download the exe from our website [here](https://fml.dev/downloads/windows.zip)
### MacOS
You can download the dmg from our website [here](https://fml.dev/downloads/macos.zip)
### Offline Desktop Application
Windows Only at the moment, download [here](https://fml.dev/downloads/windows-local.zip)

The offline application runs from a template stored on the local system and can exclusively use local templates or a hybrid of offline and templates from a web url. 

The `config.xml` is stored locally within `data > flutter_assets > assets` and is pre-configured to retrieve the `HOME_PAGE` from `value="file://templates/localtemplate.xml"` (assets/templates). 

Notice that when referencing local templates within the Offline Desktop Application `file://` is prepended onto the url.

![Offline Application Assets](https://fml.dev/assets/images/docs/offline-app-assets.png)

# Conclusion
You now have everything setup to host and serve FML templates for all platforms. We recommend checking out the links below to learn how to write Flutter Markup Language and build your application's templates.

# Whats next?
- [Your First Template](./First-Template)
- [Checkout the Widget Demo Library](https://fml.dev/#/assets/templates/examples/examples.xml)
- [Understanding Widgets](./Widget-Structure)
- [Learn Layout Strategies](./Layout-Basics)
- [Databinding Basics](./Databinding-Basics)
- [Backend Server Configuration](./Backend-server-configuration)
- [Compile Your Own Version](./Compile-your-own-version)