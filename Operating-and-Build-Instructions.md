This page provides detailed instructions on how to operate and build **AssignMate**, including information on the dependencies and system requirements for the app.

## Operating Instructions
To operate AssignMate, you will need to download the app from the App Store or Google Play Store. Once you have downloaded the app, you can create an account or log in with an existing account.

### Creating an Account
To create an account, open the AssignMate app and click on "Sign Up." Enter your email address and create a password, then click on "Create Account." You will receive a verification email; follow the instructions in the email to verify your account.

### Logging In
To log in to AssignMate, open the app and click on "Log In." Enter your email address and password, then click on "Log In."

## Build Instructions
To build **AssignMate**, you will need to have Flutter and Android Studio installed on your computer. Here are the detailed steps to build **AssignMate**:

### Installing Flutter
To install Flutter, follow these steps:

1. Download the Flutter SDK from the official Flutter website: `https://flutter.dev/docs/get-started/install`
2. Extract the Flutter SDK to a location on your computer.
3. Add the Flutter bin directory to your system path by adding the following line to your .bashrc or .zshrc file:
`export PATH="$PATH:[path-to-flutter-sdk]/flutter/bin"` Replace [path-to-flutter-sdk] with the actual path to the Flutter SDK.
4. Run the following command in your terminal to verify the Flutter installation:`flutter doctor`
This command will check your system for any required dependencies and provide instructions on how to install them if needed.

### Installing Android Studio
To install Android Studio, follow these steps:

1. Download the latest version of Android Studio from the official website: `https://developer.android.com/studio/install`
2. Install Android Studio by following the on-screen instructions.
3. Open Android Studio and install the Flutter and Dart plugins by going to "Preferences" > "Plugins" > "Search for Flutter" and "Search for Dart."

### Cloning the AssignMate Repository
To clone the AssignMate repository, follow these steps:

1. Open your terminal or command prompt.
2. Navigate to the directory where you want to store the AssignMate project.
3. Run the following command to clone the repository: `git clone https://github.com/YourUserName/AssignMate.git`
Replace "YourUserName" with your GitHub username.

### Building and Running AssignMate
To build and run AssignMate, follow these steps:

1. Open Android Studio and select "Open an Existing Project."
2. Navigate to the AssignMate repository you cloned in the previous step and select it.
3. Android Studio will automatically detect the Flutter SDK and dependencies. Click on "Run" to build and run the app.

## Dependencies
**AssignMate** has the following dependencies:

    Flutter (version 2.2.3)
    Dart (version 2.13.4)
    Firebase (version 8.3.1)
    bloc (version 8.0.2)
    flutter_bloc (version 8.0.1)
    http (version 0.13.4)
    equatable (version 2.0.3)
    mockito (version 5.0.17)
    mocktail (version 0.2.0)
    intl (version 0.17.0)
    table_calendar (version 3.0.3)
    google_nav_bar (version 5.0.6)

## System Requirements
**AssignMate** has the following system requirements:

    Operating system: Android 5.0 or later
    Processor: ARM or x86
    Disk space: 700 MB

