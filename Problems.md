#PageViewController + Multiple UIScrollView issues [fixed](https://github.com/StepicOrg/stepic-ios/commit/900b2c25fc0754de21e38175ece704a109d30aaf#diff-76b09105fdf53ff947de7dbaad974d4e) & [refactored](https://github.com/StepicOrg/stepic-ios/commit/4426a303480498ee20f60c3d88858d8560a57b11)
There is a problem in WebStepViewController. When the text of the step is wider than the screen size, the content is not scrolling. There is no such problem in release 1.1, because there are no multiple UIScrollViews used to present a step. 
## User Experience
The text of the lesson can contain images, rich text and even LaTeX formulas. Sometimes LaTeX formulas and code can be wider than the screen, like this. At first this seemed as an easy task. The expected behavior is described on the following screenshots.
![](https://cdn.pbrd.co/images/dHM6HzU0X.png)  
On the first screenshot you can see a code, which has a long line. The user should have the possibility to scroll it and then swipe to the next «step» of the lesson.
## The mechanic of behavior
### Release 1.1
UIWebView contains an inner UIScrollView, which, when content reaches it's end horizontally, allows parent to scroll content, so UIPageView UIPanGestureRecognizer is fired and everything works smoothly.
### Release 1.2
The mechanic is nearly the same, but the parent is another UIScrollView used to display both text and quiz. So there is no UIPageView UIPanGestureRecognizer fired.

## Solution
Here is the [commit](https://github.com/StepicOrg/stepic-ios/commit/900b2c25fc0754de21e38175ece704a109d30aaf#diff-76b09105fdf53ff947de7dbaad974d4e), which fixed this bad behavior. And [here](https://github.com/StepicOrg/stepic-ios/commit/4426a303480498ee20f60c3d88858d8560a57b11) is a code, refactored in a helper. The core idea is to add the third UIPanGestureRecognizer, which will handle all pan gestures and decide if it should be fired simultaneously with the recognizer of either UIPageViewController or UIWebView's UIScrollView. Also offsets should be counted precisely.
***