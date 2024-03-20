This page provides a detailed overview of the design and implementation choices made during the development of **AssignMate**.

## Design Choices
**AssignMate** was designed with the following principles in mind:

### Simplicity
The app should be easy to use and navigate, with clear and concise instructions. To achieve this design principle, we made the following design choices:

*     We used a simple and clean interface, with intuitive navigation and a consistent layout across all pages.
*     We limited the number of features to only those that are necessary for managing assignments and collaborating with peers.
*     We used a minimal color palette and typography to create a clean and modern look.

### Functionality
The app should provide all the necessary features to manage assignments and collaborate with peers. To achieve this design principle, we made the following design choices:

*     We included features such as due date reminders, file sharing, direct messaging, and group chat.
*     We ensured that all features are easily accessible and clearly labeled.

### Aesthetics
The app should have a clean and modern design, with a consistent color scheme and typography. To achieve this design principle, we made the following design choices:

*     We used Google's Material Design guidelines to create a consistent design language across all Android devices.
*     We used a consistent color scheme and typography to create a cohesive look and feel throughout the app.
*     We used custom-designed icons and graphics to add personality and style to the app.

To implement these design choices, we used the following design tools and frameworks:

### Material Design
AssignMate follows Google's Material Design guidelines, which provides a consistent design language across all Android devices. Material Design uses bold graphics, intentional white space, and a minimal color palette to create a clean and modern look.

To implement Material Design, we used the following design tools and frameworks:

    material_design_icons_flutter: For adding Material Design icons to the app.
    flutter_svg: For adding custom-designed graphics and icons to the app.
    google_fonts: For adding custom fonts and typography to the app.

### Flutter Framework
AssignMate was built using the Flutter framework, which allowed us to create a beautiful and functional app with a single codebase. Flutter provides a rich set of pre-built widgets and tools, which allowed us to create custom designs and animations quickly and easily.

To implement the design choices using Flutter, we used the following tools and frameworks:

    Provider: For managing state and data throughout the app.
    Bloc: For managing the app's business logic and state management.
    flutter_staggered_grid_view: For creating dynamic and responsive layouts in the app.
    animated_text_kit: For adding custom animations to the app.

## Implementation Choices
**AssignMate** was implemented using the following technologies and frameworks:

### Firebase
AssignMate uses Firebase for user authentication, database storage, and cloud messaging. Firebase allowed us to easily integrate these features into the app without having to build them from scratch.

To implement Firebase, we used the following tools and frameworks:

    firebase_auth: For managing user authentication.
    cloud_firestore: For managing database storage.
    firebase_messaging: For managing cloud messaging.

### Flutter Packages
AssignMate uses the following Flutter packages to add additional functionality to the app:

    intl: For formatting dates and times in a localized format.
    flutter_calendar_carousel: For displaying the calendar on the home page.
    flutter_bloc: For managing the state of the app.

## State Management
AssignMate uses the BLoC (Business Logic Component) pattern for state management. This pattern separates the business logic from the UI and allows for easy testing and debugging of the app. To implement BLoC, we used the following tools and frameworks:

    bloc: For managing the app's business logic and state management.
    flutter_bloc: For integrating BLoC with Flutter and simplifying state management.

We also used the provider package for simple state management, such as passing data between pages.