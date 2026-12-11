# Project 01 | Profile Card App

## Materials You Need

| Type | Resource | Purpose |
| :--- | :--- | :--- |
| **Tool** | [DartPad](https://dartpad.dev) | Free browser-based editor that runs Flutter apps with no local installation required. |
| **Reading** | [Flutter Documentation](https://docs.flutter.dev) | Official guides for layouts, the widgets catalogue, and cookbook examples. |
| **Reading** | [Dart Language Tour](https://dart.dev/language) | Quick reference for variables, functions, and classes in Dart. |
| **Data** | Your Details | A name, role, email, phone number, and city to display (use real or fictional details—never someone else's private information). |

---

## Step-by-Step Guide

1. **Open DartPad**
   - Go to [dartpad.dev](https://dartpad.dev), select **New** → **Flutter**, and clear the sample code.
2. **Create the App Skeleton**
   - Add `main()` calling `runApp(const ProfileCardApp())`, returning a `MaterialApp` with `useMaterial3: true` and a `Scaffold` containing an `AppBar` and `body`.
3. **Add the Card Container**
   - Wrap the card in `Center`, `SingleChildScrollView`, and `ConstrainedBox(constraints: BoxConstraints(maxWidth: 360))` so it stays centered and adapts cleanly to narrow phone screens.
4. **Add the Avatar**
   - Use `CircleAvatar` with a `backgroundColor` and initials `Text` as its child.
5. **Add Name and Role**
   - Use `Text` widgets with distinct `TextStyle` sizes and weights, spaced with `SizedBox` (plus a styled `Container` badge for the role).
6. **Add Contact Rows**
   - Build three contact rows (email, phone, location) using `Row`, `Icon`, `SizedBox`, and `Expanded` + `Text` to prevent overflow on narrow screens.
7. **Refactor into `ContactRow`**
   - Extract the repeated row layout into a reusable `StatelessWidget` named `ContactRow` taking `icon` and `text` parameters.
8. **Run & Take a Narrow-Phone Screenshot**
   - Click **Run** in DartPad, verify zero console errors, resize the preview pane to a narrow phone width (around `360px`–`390px`), and take a screenshot.

---

## Check Your Work Before You Submit

- [x] **The app runs without errors in DartPad**
- [x] **The card is centred and has a maximum width** (`Center` + `ConstrainedBox(maxWidth: 360)`)
- [x] **Avatar, name, role and three contact rows are shown**
- [x] **`ContactRow` is a reusable widget** (`StatelessWidget` with `icon` and `text` fields)
- [x] **The screenshot shows a narrow phone layout**

---

## Screenshots

### Narrow Phone Layout (Mobile)
![Profile Card App - Mobile View](screenshots/mobile-view.png)

### Tablet Layout
![Profile Card App - Tablet View](screenshots/tablet-view.png)

### Desktop / Full Preview
![Profile Card App - Desktop View](screenshots/desktop-view.png)

---

## What to Submit

1. **Your DartPad share link** (from DartPad's **Share** / **Gist** option, or a link to your hosted code).
2. **A screenshot of the running app** in a narrow phone layout.
3. **A sentence on what a widget is:**
   > *A widget in Flutter is an immutable building block that describes part of the user interface—such as layout, text, icons, or styling—which Flutter composes into a widget tree to render the screen.*
