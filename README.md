# Week 15 Submission Folder — Flutter Navigation and Forms (Dark Theme)

This folder contains all required items for **Week 15: Flutter Navigation and Forms**:

1. **Flutter Source (`week15_navigation_forms/`)**:
   - `pubspec.yaml`
   - `lib/main.dart` (Named routes `'/'` and `'/confirmation'` + Dark Theme)
   - `lib/screens/form_screen.dart` (`Form`, `GlobalKey<FormState>`, `TextEditingController`, validation, `Navigator.pushNamed`)
   - `lib/screens/confirmation_screen.dart` (Route arguments reading, display of submitted values, `Navigator.pop(context)`)
   - `lib/models/registration_data.dart` (`RegistrationData` argument class)
2. **Route Map (`02_route_map.png`)**: Shows `'/'` (FormScreen) and `'/confirmation'` (ConfirmationScreen) with forward/back navigation paths.
3. **Form Screenshot (`03_form_screenshot.png`)**: Shows the dark-themed form with Full Name and Email Address input fields.
4. **Validation Screenshot (`04_validation_screenshot.png`)**: Shows specific validation error messages for blank name and malformed email.
5. **Confirmation Screenshot (`05_confirmation_screenshot.png`)**: Shows a successfully submitted name and email on the confirmation screen.
