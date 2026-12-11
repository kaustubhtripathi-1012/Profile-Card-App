# Profile Card App

A single-screen Flutter application built with Material 3 that displays a centered, responsive profile card with an avatar, name, role badge, and contact details.

## Main Concept

- **Widget Tree & Composition:** Flutter builds UIs by composing immutable widgets into a nested tree (`MaterialApp` → `Scaffold` → `Center` → `ConstrainedBox` → `Card`).
- **Responsive Layout:** `Center`, `SingleChildScrollView`, and `ConstrainedBox(maxWidth: 360)` keep the card centered and readable across narrow phone, tablet, and desktop screens.
- **Reusable Custom Widget (`ContactRow`):** Extracts repeated `Icon` + `Text` rows into a reusable `StatelessWidget` with `Expanded` text to prevent overflow on narrow screens.
- **What is a Widget?** A widget in Flutter is an immutable building block that describes part of the user interface—such as layout, text, icons, or styling—which Flutter composes into a widget tree to render the screen.

## How to Run in DartPad

1. Open [dartpad.dev](https://dartpad.dev/).
2. Select **New** → **Flutter** and clear the default code in the editor.
3. Copy the code from [`main.dart`](main.dart) and paste it into the DartPad editor.
4. Click **Run** to compile and launch the app.
5. Use the device selector in the preview toolbar (**Mobile**, **Tablet**, or **Desktop**) to test the responsive layout.

## Screenshots

### Mobile (Narrow Phone Layout)
<img src="screenshots/mobile-view.png" alt="Profile Card App - Mobile View" width="280" />

### Tablet Layout
<img src="screenshots/tablet-view.png" alt="Profile Card App - Tablet View" width="360" />

### Desktop / Full size layout
<img src="screenshots/desktop-view.png" alt="Profile Card App - Desktop View" width="420" />
