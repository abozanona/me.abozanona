---
title: How to trace the HTTP requests coming from an Android application
date: 2026-10-03 23:23:23
categories: technical
---

A while ago I came across an interesting Android application that shows some really useful data, and I wanted to scrape that data and use it in my own way. The application doesn't have a website, and the data is only available inside the app, so the first thing I needed to know was: where does this app get its data from?

In this article, I will talk about my experience in how I traced the HTTP requests sent by an Android application using an Android emulator on my Mac along with [HTTP Toolkit](https://httptoolkit.com/).

<!--more-->

**Disclaimer**: Intercepting the traffic of an application and scraping its data may violate the terms of service of that application. Ensure you are aware of the legal and ethical considerations when using this technique, and use it responsibly.

Most mobile applications are just a nice UI on top of a set of HTTP APIs. If I can see the requests the app sends and the responses it receives, I can call the same APIs myself and get the data directly without the need to open the app at all.

The problem is that, unlike the browser, you don't have a "Network" tab in your phone to see what's happening behind the scenes. Also, most of the apps today use HTTPS, so even if you sniff the traffic you will only see encrypted data. To read the traffic, you need a proxy that sits between the app and the internet, and you need the device to trust that proxy's certificate.

This is where [HTTP Toolkit](https://httptoolkit.com/) shines. It's a tool that intercepts HTTP(S) traffic, and it has a very simple integration with Android devices: it installs its own CA certificate on the device and routes all the traffic through itself. And if the device is rooted (which is the case for emulators with a `google_apis` image), it can inject its certificate as a **system** certificate, which means that most of the apps will trust it without any modification.

## Setting up the emulator

I didn't want to use my own phone for this, so I created an Android emulator from the command line. Since I'm using a Mac with an Apple silicon chip, I used the `arm64-v8a` system image.

First, download the system image:

```bash
sdkmanager "system-images;android-35;google_apis;arm64-v8a"
```

Then create a new virtual device using that image:

```bash
avdmanager create avd -n MyMacEmulator -k "system-images;android-35;google_apis;arm64-v8a"
```

And start it:

```bash
emulator -avd MyMacEmulator
```

To make sure that the emulator is running and is visible to `adb`, run:

```bash
adb devices
```

You should see something like `emulator-5554    device` in the list.

## Intercepting the traffic

With the emulator running, here's how I used HTTP Toolkit to capture the traffic:

1. **Install HTTP Toolkit**: download it from [httptoolkit.com](https://httptoolkit.com/) and install it on your Mac. The free version is enough for this.
2. **Open the Intercept page**: when you open HTTP Toolkit, you land on the **Intercept** page. It lists all the ways you can capture traffic: browsers, terminals, Docker containers, Android devices and more.
3. **Choose "Android device via ADB"**: HTTP Toolkit uses `adb` to find the running emulator. If the option is disabled, make sure `adb devices` lists your emulator, and that `adb` is in your `PATH`.
4. **Let it set up the emulator**: HTTP Toolkit installs its companion app on the emulator. Because the `google_apis` image is rootable, it uses root to add its CA certificate to the **system** certificate store, so apps will trust it.
5. **Accept the prompts on the emulator**: the companion app asks permission to create a VPN connection. Accept it. This VPN doesn't leave your machine, it just sends all the emulator's traffic through HTTP Toolkit. You should see a notification on the emulator saying the device is being intercepted.
6. **Install and open the target app**: install the app you want to trace (more on that below), open it, and use it as normal, opening the screens that show the data you want.
7. **Inspect the requests on the View page**: in HTTP Toolkit, go to the **View** page. Every request the app sends shows up there. Click a request to see its URL, method, headers, request body and the full response. The search bar at the top lets you filter by domain or keyword (for example, the domain of the app's API) to hide the noise from Google services.
8. **Replicate the requests**: once you've found the request that returns the data you want, look at which headers it needs (auth tokens, API keys, custom `User-Agent`, etc.). You can then send the same request from your own script. HTTP Toolkit can also export a request as code (cURL, Python, JavaScript, ...), which saves some time.

When you're done, click **Disconnect** in HTTP Toolkit, or stop the VPN from the notification on the emulator.

From there, it was easy to understand how the APIs worked and to write a small script that pulls the data directly, without opening the app at all.

## Why not `google_apis_playstore`?

The first thing I tried was to use the `google_apis_playstore` image, because I wanted to install the application directly from Google Play:

```bash
sdkmanager "system-images;android-35;google_apis_playstore;arm64-v8a"

avdmanager create avd -n MyMacEmulator -k "system-images;android-35;google_apis_playstore;arm64-v8a"

emulator -avd MyMacEmulator
```

This didn't work. Images that come with Google Play are production builds, they are not rooted and you cannot run `adb root` on them because of Google Play restrictions. Without root, HTTP Toolkit cannot install its certificate as a system certificate, and since Android 7, apps don't trust user installed certificates by default. So all the HTTPS requests sent by the app will fail, and you won't see anything useful.

I also tried to go down the path of patching the image's ramdisk to root it, and if you want to try that too, make sure to back up the original ramdisk first so that you can restore it if anything goes wrong:

```bash
RAMDISK="$ANDROID_HOME/system-images/android-35/google_apis_playstore/arm64-v8a/ramdisk.img"
cp "$RAMDISK" "$RAMDISK.backup"
```

But honestly, it's not worth the hassle. The simpler solution is to use the `google_apis` image (which has no Play Store but is rootable) and install the application from an APK file instead. You can download the APK from one of the APK mirror websites, or extract it from a real device where the app is installed, and then install it in the emulator using:

```bash
adb install app.apk
```

## Cleaning up

When you're done, you can kill the running emulator and remove it from your local storage:

```bash
# 1. Kill the running emulator session
adb emu kill

# 2. Wipe the emulator from your local storage
avdmanager delete avd -n MyMacEmulator
```

Tracing the requests of a mobile application used to be a hard task, but with an emulator and HTTP Toolkit it only took me a few minutes to understand how the application gets its data. The only tricky part was the Google Play image, and once I switched to the `google_apis` image and installed the app from an APK, everything worked smoothly.
