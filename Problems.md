#PageViewController + Multiple UIScrollView issues [fixed](https://github.com/StepicOrg/stepic-ios/commit/900b2c25fc0754de21e38175ece704a109d30aaf#diff-76b09105fdf53ff947de7dbaad974d4e)
There is a problem in WebStepViewController. When the text of the step is wider than the screen size, the content is not scrolling. There is no such problem in release 1.1, because there are no multiple UIScrollViews used to present a step. 
## The mechanic of behavior
### Release 1.1
UIWebView contains an inner UIScrollView, which, when content reaches it's end horizontally, allows parent to scroll content, so UIPageView panGestureRecognizer is fired and everything works smoothly.
### Release 1.2
The mechanic is nearly the same, but the parent is another UIScrollView used to display both text and quiz. So there is no UIPageView panGestureRecognizer fired.

***