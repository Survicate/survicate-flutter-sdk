## 10.1.0 (2026-12-29)
#### New
- Questions can now show answers in flipped order: half of respondents see the default order, the other half see it reversed. Works for single choice, multiple choice, CSAT, and matrix questions (separate settings for rows and columns). Pinned answers stay in place.
#### Updated
- Bumping up reference of Android to 10.1.0
- Bumping up reference of iOS to 10.1.0
- iOS integration now requires Swift Package Manager and Flutter 3.27 or higher. CocoaPods is no longer supported.
#### Fixed
- An issue on iOS where AI follow-up questions were not displayed in the Text question.
- An issue on iOS where the bundled SwiftDraw could clash with your app's own SwiftDraw.

## 10.0.0 (2026-11-25)
#### New
- Date questions can now be optional and support logic.
- Multiple-choice questions support a selection limit: a range or an exact number.
- Smiley scale, rating scale, and NPS questions let you choose which answer options include a comment field.
#### Improved
- The survey background overlay is now black at 50% opacity.
- On Android, the submit button stays visible above the keyboard on taller screens.
#### Updated
- The minimum iOS deployment target is now 15.0, matching the native SDK.
- Bumping up reference of Android to 10.0.1
- Bumping up reference of iOS to 10.0.1
#### Fixed
- An issue where a survey with the Users audience was not displayed when it used a delayed event trigger.
- An issue where a survey with a screen delay could be skipped when another survey targeted the same screen.
- An issue on iOS where quickly tapping Submit or an auto-advancing rating twice could send the same answer twice or skip the next question.
- Android builds now apply the Kotlin Gradle plugin only when built-in Kotlin is disabled or Android Gradle Plugin 8 or earlier is used.
- The Android plugin now compiles against API 35 to meet the minimum compile SDK required by its dependencies.

## 9.0.0 (2026-10-16)
#### New
- File upload question type added: respondents can upload files (documents, images, audio, and video) as their answer. The accepted number of files per question and file types are configurable in the survey, but depend on the subscription plan. The plan also sets the maximum file size and storage quota. Surveys with a file upload question are not shown in earlier SDK versions.
#### Improved
- The selected option in the Smiley scale question is now enlarged and the other options are dimmed, making the chosen answer easier to spot.
#### Updated
- Bumping up reference of Android to 9.0.1
- Bumping up reference of iOS to 9.0.1
- AndroidX Annotation on Android to 1.11.0
- AndroidX ConstraintLayout on Android to 2.2.2
#### Fixed
- Question images on Android rendering too small on high-density screens.

### 8.3.2 (2026-08-13)
#### Updated
- Bumping up reference of iOS to 8.3.2
#### Fixed
- An issue on iOS where in some cases locally stored survey data could be cleared on app launch after the SDK was updated.

### 8.3.1 (2026-07-22)
#### Updated
- Bumping up reference of Android to 8.3.1
- Bumping up reference of iOS to 8.3.1
#### Fixed
- An issue on iOS where the randomized order of answer choices could change after a respondent switched the survey language.
- An issue on iOS where time-based targeting could be evaluated incorrectly.
- An issue on Android where screen readers announced an optional comment field as "required".
- Screen reader focus on Android landing on the whole question instead of the comment field.
- An issue on Android where the text cursor could move to the first input on the page after the survey language was changed.

### 8.3.0 (2026-07-01)
#### New
- Multiple choice question type has a new answer choice - None of the above. If enabled, it's always displayed at the end of the answer list and deselects other answers.
- Contact form question and integrations connection: You can decide whether to use data from the contact form question to identify respondents in integrations.
#### Updated
- Bumping up reference of Android to 8.3.0
- Bumping up reference of iOS to 8.3.0
- Pin answer: you can now pin any answer to its position during randomization (previously only the last answer could be pinned).

### 8.2.0 (2026-06-12)
#### Improved
- Backend targeting performance.
#### Updated
- Bumping up reference of Android to 8.2.0
- Bumping up reference of iOS to 8.2.0
#### Fixed
- Thread safety issues on iOS in survey targeting.
- An issue on iOS where the SDK could show as not installed in the Survicate panel.
- A bug on Android where the layout direction was not applied after screen rotation when the device's default locale was overridden.

### 8.1.1 (2026-05-29)
#### Updated
- Bumping up reference of Android to 8.1.1
- Bumping up reference of iOS to 8.1.2
- Domain used for backend targeting.
#### Fixed
- Fixed an issue on iOS with the hint message not displaying correctly in the Text question.

### 8.1.0 (2026-05-27)
#### New
- New scale styles are added in the smiley scale question type - filled and outlined - with an option to select a custom color for them. The default scale style is emojis as before.
#### Improved
- Accessibility in the survey progress bar.
#### Updated
- Bumping up reference of Android to 8.1.0
- Bumping up reference of iOS to 8.1.1
### 8.0.2 (2026-05-13)
#### Updated
- Bumping up reference of Android to 8.0.1
- Bumping up reference of iOS to 8.0.2
#### Fixed
- An issue on iOS where surveys triggered by delayed events could fail to display.
- Answer order is now preserved on Android across device configuration changes when "Randomize answers" is enabled.
- Accessibility focus of Smiley scale icons on Android versions prior to 8.0 (API < 26).

### 8.0.1 (2026-05-05)
#### Updated
- Bumping up reference of iOS to 8.0.1
#### Fixed
- A rare crash on iOS that could occur when the SDK evaluated survey display conditions while user traits were being updated at the same time.

### 8.0.0 (2026-04-15)
#### New
- Backend targeting is now available for beta testing. When enabled for your workspace, survey targeting is evaluated server-side so the same respondent won't be targeted twice across different channels (e.g. Web, Mobile) or devices.
#### Improved
- Surveys are now displayed above app navigation and system alerts on iOS.
#### Updated
- Bumping up reference of Android to 8.0.0
- Bumping up reference of iOS to 8.0.0
#### Fixed
- An issue where Bokmål (nb) and Nynorsk (nn) locale variants were not matched to the Norwegian translation.

### 7.3.0 (2026-03-27)
#### New
- You can allow respondents to select their preferred survey language. Make sure this option is enabled in the panel and that all required translations are added.
#### Updated
- Bumping up reference of Android to 7.3.0
- Bumping up reference of iOS to 7.3.0
- The SDK now requires Kotlin 2.0+ and compileSdk 35 or higher on Android.
- Kotlin to 2.1.21
- Kotlinx Coroutines Android to 1.10.2
- Kotlinx Serialization JSON to 1.8.1
- AndroidX Lifecycle Process to 2.9.4
- AndroidX RecyclerView to 1.4.0
#### Fixed
- Refined internal persistence architecture to improve thread safety on iOS.

### 7.2.0 (2026-03-03)
#### New
- Response attributes can now be attached to survey responses via `Survicate.setResponseAttributes` method. Use `ResponseAttribute` to pass key-value pairs of type String, Number, Boolean, or DateTime alongside response data.
- SDK fonts are customizable using `Survicate.setFonts`, allowing surveys to match your app's typography.
#### Updated
- Bumping up reference of Android to 7.2.0
- Bumping up reference of iOS to 7.2.0

### 7.1.0 (2026-02-18)
#### New
- You can now adjust the survey theme based on your app mode. The supported theme modes are:
  - auto (default)
  - light
  - dark

  The additional theme version should be added in the panel first.
#### Updated
- Bumping up reference of Android to 7.1.1
- Bumping up reference of iOS to 7.1.1
#### Fixed
- An issue on Android with `Powered by Survicate` logo scaling.
- An issue on iOS with scrollview height calculations in Matrix question type.
- Refined internal concurrent operations architecture to improve thread safety on iOS.

### 7.0.0 (2026-01-21)
#### New
- New operators available in Audience targeting for all attribute types:
  - "value exists"
  - "value doesn't exist"
- Added workspace key validation during SDK initialization
#### Updated
- Bumping up reference of Android to 7.0.0
- Bumping up reference of iOS to 7.0.0
- Removed Moshi dependency on Android
#### Fixed
- An issue on iOS with setLocale method requiring strict case formatting. Now it accepts locale codes in any case (e.g., zh-tw, zh-TW)
- An issue on iOS with UI glitch in survey question transition
- An issue on iOS with surveys not being shown again after being dismissed by native components

### 6.4.6 (2026-01-07)
#### Fixed
- An issue on iOS with thread safety causing crashes when accessing deallocated objects.

### 6.4.5 (2025-12-11)
#### Improved
- The Shape Rating horizontal layout on very narrow Android devices, ensuring all five items fit on the screen.
#### Fixed
- An issue on iOS with thread safety causing crashes during concurrent SDK operations.

### 6.4.4 (2025-11-26)
#### Updated
- Added Swift Package Manager support on iOS
#### Improved
- Enhanced performance of checkbox selection in multiple answer question type in iOS.
- Updated data storage handling for better iOS compatibility

### 6.4.3 (2025-10-28)
#### Updated
- XCFramework is now signed with a distribution certificate.
#### Improved
- Optimized text component behavior when focused on iOS.
#### Fixed
- An issue that prevented the screen delay trigger from firing when enterScreen() was called too soon after SDK initialization.
- An issue on iOS with screen delay trigger not being scheduled upon enterScreen() call.

### 6.4.2 (2025-09-30)
#### Improved 
- Optimized memory performance on iOS
#### Fixed
- An issue with surveys new event property operators behavior.

### 6.4.1 (2025-09-15)
#### Fixed
- An issue on iOS preventing listeners from being added at SDK initialization.

### 6.4.0 (2025-09-01)
#### New
- More operators are now available for targeting by event properties. Previously, the only option available and applied by default was "equals". Now you can select among these operators:
  - equals
  - doesn't equal
  - contains
  - doesn't contain
  - value exists
  - value doesn't exist
#### Improved
- Performance optimization on iOS by moving some SDK initialization tasks to a background thread.

### 6.3.5 (2025-08-25)
#### Improved
- Performance optimization on Android by moving some SDK initialization tasks to a background thread.
#### Fixed
- An issue on iOS with delayed event triggers conflicting with workspace refresh attempts.
- An issue on iOS with thread-safety causing crashes during concurrent SDK initialization.
- An issue on iOS with thread safety that occurred when loading plist properties from background threads, ensuring proper synchronization and preventing potential crashes during configuration loading.
- An issue on Android where an instantly recurring survey with a delayed event trigger could reappear after being closed in long app sessions.
#### Updated
- AndroidX AppCompat to 1.7.1
- AndroidX Autofill to 1.3.0
- Added OkHttp 4.12.0 dependency
- Added AndroidX Lifecycle Process 2.8.7 dependency

### 6.3.4 (2025-07-22)
#### Fixed
- An issue on iOS with scroll in `single answer selection` and `multiple answer selection` question types after selecting an answer.

### 6.3.3 (2025-07-18)
#### Fixed
- An issue on iOS with non wrapping description text in `nps`, `rating numerical` and `rating shape` question types.
- An issue on iOS with resolving survey language based on device language instead of the app language.
- An issue on iOS with submit section visibility in `single answer selection`, `nps`, `smiley scale` and `rating` question types when the question is set as mandatory and disclaimer is present.

## 6.3.2 (2025-06-12)
### Improved
- Horizontal layout for Shape and Numerical Rating questions to fit the screen width even on smaller devices on Android.

## 6.3.1 (2025-05-26)
### Fixed
- An issue with invalid response language attribute in analysis tab after using `setLocale()` method on iOS.

## 6.3.0 (2025-05-22)
### New
- In text question type, it's now possible to have 1 or 2 follow-up questions generated by AI to clarify the initial answer and collect more details.
- Survey language can be changed independently of the app's language by using a new locale-forcing method.
- Survey translations and audience language filter now support regional localizations.
### Improved
- Accessibility in all question types following the WCAG standard.
- Nested scrolling in input fields for Text questions and comments on Android.
### Updated
- Bumping up reference of Android to 6.3.0.
- Bumping up reference of iOS to 6.3.0.
### Fixed
- Legend text alignment and item spacing in Rating and NPS questions for right-to-left languages on Android.
- Footer's logo placement in RTL layout on Android.

## 6.2.0 (2025-03-18)
### New
- You can add images to every question type. Available image placement options are above and under the questions.
### Updated
- Bumping up reference of Android to 6.2.0.
- Bumping up reference of iOS to 6.2.0.

## 6.1.0 (2025-03-12)
### New
- You can add a disclaimer with or without a consent checkbox to all question types.
### Improved
- Enhanced support for landscape orientation.
### Updated
- Bumping up reference of Android to 6.1.0.
- Bumping up reference of iOS to 6.1.0.
### Fixed
- The "has any value" logic condition in Matrix question now applies also to partial and empty answers.

## 6.0.0 (2025-02-19)
### Breaking
- SDK requires CompileSDK 34 or higher.
- SDK requires minimum deployment target of iOS 14.
### New
- Survey logic has been split into 2 types - Branch and Display logic.
- Branch logic includes all the previously available logic settings that allow you to select which question your respondents should see next based on their response to the current question.
- A new type of logic - Display logic - allows you to decide whether the current question should be shown or not based on the respondents’ answers to the questions earlier in the survey.
### Improved
- Surveys are now displayed consecutively, if more than one survey meets the targeting criteria (instantly recurring surveys without event trigger will result in showing the survey in a loop).
- Improved animation on survey close and completion.
### Updated
- Bumping up reference of Android to 6.0.0.
- Bumping up reference of iOS to 6.0.0.
### Fixed
- An issue on iOS with answer selection in `shape` question.

## 5.5.2 (2024-12-20)
### Fixed
- Fixed an issue with Android's `getNetworkCapabilities` method that could occasionally cause exceptions during SDK initialization.
- Fixed a crash on iOS caused by non-thread-safe access to `localizedDescription` during error logging.

## 5.5.1 (2024-12-10)
### Fixed
- Fixed an issue on iOS where comments were missing in event listeners.
- Fixed an issue on iOS where in Smiley Scale question in some cases the submit button was disabled.
- Fixed an issue on iOS with missing submit button in Multiple Answer question.
- Fixed an issue on iOS with missing comment field in CSAT question when answer is mandatory.

## 5.5.0 (2024-12-06)
### New
- You can now add a comment field to NPS, Smiley scale, Rating scale, Matrix, and Date question types. There is also a comment title available for all comment fields. You can use it to ask a question and give your respondents some context of what you would like to see in the comment.
### Updated
- AndroidX Annotation to 1.9.1.
- Coroutines Android to 1.9.0.

## 5.4.0 (2024-10-23)
### New
- Each question type except Welcome message, Date, and Thank you screen can be set as mandatory or optional.
### Improved
- Accessibility features for Matrix question, survey progress indicator, and navigation buttons.

## 5.3.0 (2024-09-13)
### New
- Once an event is invoked in the app, its name and property names are also sent to Survicate’s panel now. They will be shown as suggestions when a user configures event targeting of a survey.

## 5.2.0 (2024-09-05)
### New
- New conditions are available in event targeting:
    - Time delay after event occurrence.
    - Number of event occurrences.
    - Time of the first occurrence.
    - Time of the last occurrence.

  If multiple conditions are applied, all of them should be met for a survey to appear.
### Updated
- Bumping up reference of Android to 5.2.0.
- Bumping up reference of iOS to 5.2.0.
### Fixed
- Fixed an issue with submit button visibility in single choice question on iOS.

## 5.1.1 (2024-08-01)
### Updated
- Bumping up reference of Android to 5.1.1.
- Bumping up reference of iOS to 5.1.2.
### Improved
- More distinguishable emojis in the 3-choice Smiley scale.
### Fixed
- Excessive spacing between Smiley scale emojis in the 3-choice layout.
- Back button icon color on dark backgrounds on Android.
- An issue on Android where "Submit" was displayed instead of "Start Survey" on the welcome CTA point after navigating back to it.
- Issue on iOS with non visible Submit button in multiple choice questions.

## 5.1.0 (2024-07-19)
### New
- Navigation buttons are available now. When enabled, your survey respondents can go back to the previous questions, see their selected answers, and change them if necessary.
### Improved
- Higher resolution of Smiley scale icons on Android.
### Updated
- Bumping up reference of Android to 5.1.0.
- Bumping up reference of iOS to 5.1.1.
### Fixed
- Propagating Matrix answer in `SurvicateAnswer.value` of event listener.
- An issue on Android that resulted in unexpected vertical padding for Matrix question in full screen mode.
- Configuration json will be printed in console only in verbose log level on iOS.

## 5.0.0 (2024-06-19)
### New
- Matrix question type added.
### Updated
- Bumping up reference of Android to 5.0.0.
- Bumping up reference of iOS to 5.0.0.
### Fixed
- UI state bugs related to Activity's configuration changes.
- Animation resource names that could conflict with resources of the app or other libraries on Android.
- An issue on iOS where `setUserTraits` cleared previously set user traits.

## 4.4.0 (2024-05-09)
### New
- New targeting option available – event properties. You can add multiple properties to one event and join them with either "or" or "and" operator. Property names and values are case-sensitive. Only string values are supported.
- SDK now supports listeners.
### Updated
- Bumping up reference of Android to 4.4.0.
- Bumping up reference of iOS to 4.4.0.
### Fixed
- A bug in Android that could prevent a survey from being displayed if a delay was set for multiple screens in the panel.
- Horizontal mode support for Numerical Rating question for up to 5 items in Android.

## 4.3.0 (2024-03-26)
### New
- More flexible survey recurring options are available now. Now you can specify how many days / weeks / months / years should pass before the survey can appear again. It’s also possible to set after how many days / weeks / months / years the survey should stop recurring.
- If you run several mobile surveys, now you can use survey throttling settings to specify a time frame that should pass between showing them. Use global throttling to set the same time frame for all your mobile surveys. Or use the survey level throttling to override the global settings and specify a different period before showing a particular survey.
### Updated
- Bumping up reference of Android to 4.3.0.
- Bumping up reference of iOS to 4.3.0.
### Fixed
- Issue with recursive display of non-recurring survey on iOS.

## 4.2.0 (2024-03-20)
### New
- New targeting filter is available - screen orientation (portrait mode or landscape mode targeting). You can either include or exclude one of the orientation modes.
### Updated
- Bumping up reference of Android to 4.2.0.
- Bumping up reference of iOS to 4.2.0.
### Improved
- Performance enhancements in answers synchronization on Android.
### Fixed
- An issue where SurveyActivity could crash when it was restored after process termination on Android.
- A race condition in the recalling feature on Android.

## 4.0.1 (2024-01-23)
### Updated
- Bumping up reference of Android to 4.0.2.
- Bumping up reference of iOS to 4.0.2.
### Improved
- Date format in user traits recalling.
### Fixed
- A bug where users could see survey more times than specified in recurrence settings if SDK was updated in meantime.
- Sending user attributes to backend only when necessary in Android.
- An issue where Thank you screen don't close survey in classic theme in iOS.

## 4.0.0 (2024-01-09)
### New
- User conditions targeting is changed to the audience targeting: create an audience that will be available for usage among all your mobile surveys. Enable multiple audiences at the same time in one survey if necessary.
- User attributes now support not only string values but also numbers, boolean, and datetime values.
- New attribute operators are available to support new data types.
- Survey audience can be set not only by including a set of respondents who met the required criteria but also by excluding those who should not see the survey.
- And / or operators in audience targeting are switchable now: within one attribute filter that has several attributes in it and between different filters.
### Breaking
- Method `setUserTrait` now takes single `UserTrait` argument instead of two String arguments.
- Method `setUserTraits` now takes `List<UserTrait>` argument instead of `Map<String, String>` argument.
### Updated
- Bumping up reference of Android to 4.0.1.
- Bumping up reference of iOS to 4.0.0.
- Use `NetworkCapabilities` to check internet connection (API 24+).
- Migrate to `WindowCompat` APIs for setting full screen background.
### Fixed
- Fixed invalid survey closing when app has specified `android:enableOnBackInvokedCallback="true"` in the AndroidManifest.xml.

## 3.0.5 (2023-12-14)
### Updated
- Bumping up references: Android to 3.0.6.
- AGP to 8.1.2.
- Kotlin to 1.9.10.
- AndroidX RecyclerView to 1.3.2.
- Creating User Trait requires non null key.
- Added a Proguard rule for User Traits.
### Fixed
- Issue on Android with saving User Traits that could cause crash whenever saved User Trait key was null.
- Issue on Android where answers saved without internet were not synchronized in next app sessions.
- Issue on Android with javadoc generation.

## 3.0.4 (2023-10-02)
### Fixed
- Bumping up references: Android to 3.0.4 and iOS to 3.0.4.
- Issue on iOS where surveys were not translated when app language was set to dialect.
- Issue on iOS where rating scale question answer ID was missing in listener.
- On Android, added image scaling to shapes rating questions to fit all answers on the screen in horizontal layout.
- Issue on Android on Thank You question with button's title not using text from survey settings.
- Issue on Android where in some cases survey was not dismissible.

## 3.0.2 (2023-09-19)
### New
- First version of the SDK, with references to the native Survicate SDKs version 3.0.2.
