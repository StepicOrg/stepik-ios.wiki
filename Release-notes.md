# Release 1.4β
* Added multiple target support
* Added video player for steps, but it still needs some fixes, which are:
 * Control icons and colors [fixed](https://github.com/StepicOrg/stepic-ios/commit/2e56070ce93f6a5848a9b3ed9358e51a209e5f81)
 * Fade in/out behavior [fixed](https://github.com/StepicOrg/stepic-ios/commit/eb373362be2eaf0ff9ead98ec1fd7a8a63078aac)
 * Some inner VideoQuality refactoring (may be really **critical**!) [fixed](https://github.com/StepicOrg/stepic-ios/commit/2cfe35ad9568135c6847b2f59c99f43657ee8d30)
 * Behavior with bad connection [fixed](https://github.com/StepicOrg/stepic-ios/commit/3e694dcf6b4efe49b0456421cfdfea0bae7cb97d)

# Release 1.3
* Offline LaTeX rendering support
* Intro video in a player for new courses
* New units UI, which shows progress bars
* Some placeholders for units & sections, removed red annoying error messages when they are not needed
* Fixed quizzes bugs:
 * Bug, when teacher or stuff could not send submission
 * Bug with a free answer encoding
* Some changes in course information screen
* Text Fields on login and registration screens now have correct autocapitalization and autocorrection mode
* Now when you either enroll or unenroll to any course. it appears/disappears in myCourses automatically, without any refresh needed.
* Inside: database new version migration, that can possibly cause a longer launch in the first time

# Release 1.2
* Quizzes
 * Multiple Choice (both checkboxes and radiobuttons)
 * String
 * Math
 * Number
 * Free answer (without peer review and attachments)
* Fixed video playback without internet connection crash
* Changed the step displaying mechanism (dynamic content height calculation), had some problems described in a "Problems" tab - interesting, just look at it and see the solution
* New FreeAnswer step icon

# Release 1.1
* Courses search mechanism
* Swapped "my courses" and "all courses" tabs
* Fixed popup bug on custom WebViewController
* A generic course controller architecture