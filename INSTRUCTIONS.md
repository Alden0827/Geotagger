# How to Build and Run the WebView App

This document provides instructions on how to build and run the Android application from the source code.

## Prerequisites

Before you begin, you will need the following software installed on your machine:

*   **Android Studio**: The official Integrated Development Environment (IDE) for Android app development. You can download it from the [Android Developer website](https://developer.android.com/studio).
*   **Java Development Kit (JDK)**: Android Studio comes with its own embedded JDK, so you typically don't need to install it separately.

## Building the Application

1.  **Open the Project in Android Studio**:
    *   Launch Android Studio.
    *   From the Welcome screen, select **"Open an Existing Project"**.
    *   Navigate to the root directory of this project (the directory containing the `build.gradle` and `settings.gradle` files) and select it.
    *   Android Studio will import the project and download the necessary dependencies using Gradle. This may take a few minutes.

2.  **Build the Project**:
    *   Once the project is synced, you can build it by selecting **Build > Make Project** from the top menu bar.
    *   You can also build the project by clicking the "hammer" icon in the toolbar.
    *   If the build is successful, you will see a "BUILD SUCCESSFUL" message in the "Build" window at the bottom of Android Studio.

## Running the Application

You can run the application on an Android emulator or a physical Android device.

### Running on an Android Emulator

1.  **Create an Android Virtual Device (AVD)**:
    *   In Android Studio, open the **AVD Manager** by selecting **Tools > AVD Manager** from the menu bar.
    *   Click on **"Create Virtual Device..."**.
    *   Choose a hardware profile (e.g., a Pixel device) and click **"Next"**.
    *   Select a system image (e.g., the latest stable version of Android) and click **"Next"**. You may need to download the system image if you don't have it already.
    *   Give your AVD a name and click **"Finish"**.

2.  **Run the App on the Emulator**:
    *   Select the AVD you just created from the device dropdown menu in the toolbar (it's next to the "Run" button).
    *   Click the green "Run" button (the triangle icon) or select **Run > Run 'app'** from the menu bar.
    *   Android Studio will build the app, install it on the emulator, and launch it.

### Running on a Physical Device

1.  **Enable USB Debugging on Your Device**:
    *   On your Android device, go to **Settings > About phone**.
    *   Tap on the **"Build number"** seven times to enable **Developer options**.
    *   Go back to the main Settings screen, and you should now see **"Developer options"**.
    *   Go into **Developer options** and enable **"USB debugging"**.

2.  **Connect Your Device**:
    *   Connect your Android device to your computer using a USB cable.
    *   You may see a prompt on your device to "Allow USB debugging". Tap **"Allow"**.

3.  **Run the App on the Device**:
    *   Your device should now appear in the device dropdown menu in the Android Studio toolbar.
    *   Select your device and click the "Run" button.
    *   Android Studio will build the app, install it on your device, and launch it.
