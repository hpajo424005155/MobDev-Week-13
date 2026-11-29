# Week 13 Activity: Static Flutter Screen

**Name:** Harvey Pajo

**Section:** BSIT 3.2

**Date:** November 24, 2026

**Course:** PC16 – Mobile Development with Lab

## Project Overview
This project is a Flutter application that demonstrates the creation of a single-screen static user interface based on my Week 2 Figma design. It focuses on verifying the Flutter environment setup and using standard Material Design widgets to replicate a specific layout without implementing navigation or interactive features.

## Features Implemented (Based on Rubric)
1. **Single Screen:** 
   - `NewOrderScreen` (Frame 1 from Figma)
2. **Widget Composition:** Uses `Scaffold`, `AppBar`, `Row`, `Column`, `Expanded`, and `Container` for layouts.
3. **Stack and Positioned:** The food cards use a `Stack` with a `Positioned` widget to display a red "NEW" badge overlapping the food image (with `clipBehavior: Clip.none`).
4. **Image Asset:** Uses `Image.asset` to display local images (`burger.png`, `pizza.png`, `iced_tea.png`, `soft_drinks.png`) with `BoxFit.cover`.
5. **Sizing and Spacing:** Utilizes `Padding`, `SizedBox`, and `Expanded` to ensure a clean layout without overflow on mobile screens. It also uses `SafeArea` to avoid overlapping with phone notches.
6. **ThemeData:** The app uses a consistent color theme (Teal) defined in `MaterialApp`.

## How to Run
1. Make sure you have the Flutter SDK installed.
2. Open the terminal in the project folder.
3. Run the following command to get the dependencies:
   ```bash
   flutter pub get
