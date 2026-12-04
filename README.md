# Calories

A simple Android app that estimates daily calorie needs based on weight, gender and activity level.
Built with Kotlin and Jetpack Compose as an exercise for the *Mobile Programming with Native
Technologies* course at Oulu University of Applied Sciences (Oamk).

## Features

- Weight input (numeric keyboard)
- Gender selection with radio buttons
- Activity intensity selection from a dropdown menu
- Calculate button that shows the estimated daily calorie need

## Calculation

| Gender | Formula                             |
|--------|-------------------------------------|
| Male   | `(879 + 10.2 × weight) × intensity` |
| Female | `(795 + 7.18 × weight) × intensity` |

| Intensity | Multiplier |
|-----------|------------|
| Light     | 1.3        |
| Usual     | 1.5        |
| Moderate  | 1.7        |
| Hard      | 2.0        |
| Very hard | 2.2        |

## Tech stack

- Kotlin
- Jetpack Compose + Material 3
- `androidx.compose.material:material-icons-core` (dropdown arrow icons)

## Running the app

1. Clone the repository and open it in Android Studio
2. Let Gradle sync finish
3. Run on an emulator or a physical device (minSdk 26)