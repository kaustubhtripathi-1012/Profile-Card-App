# Profile Card App

A single-screen Flutter application built with Material 3 that displays a centered, responsive profile card with an avatar, name, role badge, and contact details.

## Main Concept

- **Widget Tree & Composition:** Flutter builds UIs by composing immutable widgets into a nested tree (`MaterialApp` → `Scaffold` → `Center` → `ConstrainedBox` → `Card`).
- **Responsive Layout:** `Center`, `SingleChildScrollView`, and `ConstrainedBox(maxWidth: 360)` keep the card centered and readable across narrow phone, tablet, and desktop screens.
- **Reusable Custom Widget (`ContactRow`):** Extracts repeated `Icon` + `Text` rows into a reusable `StatelessWidget` with `Expanded` text to prevent overflow on narrow screens.
- **What is a Widget?** A widget in Flutter is an immutable building block that describes part of the user interface—such as layout, text, icons, or styling—which Flutter composes into a widget tree to render the screen.

## Screenshots

### Mobile (Narrow Phone Layout)
![Profile Card App - Mobile View](screenshots/mobile-view.png)

### Tablet
![Profile Card App - Tablet View](screenshots/tablet-view.png)

### Desktop
![Profile Card App - Desktop View](screenshots/desktop-view.png)
