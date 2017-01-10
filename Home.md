


Question-1:Diff bwtween implicit wait and thread.sleep()
=>Implicit wait: An implicit wait is to tell WebDriver to poll the DOM for a certain amount of time when trying to find an element or elements if they are not immediately available. The default setting is 0

Thread.sleep() In sleep code will always wait for mentioned seconds inside the parentheses even in case working page is ready after 1 sec. So this can slow the tests.

=>Implicit Wait time is applied to all the elements in the script whereas Explicit Wait time is applied only to those elements which are intended by us

=>In Implicit Wait, we need not specify "ExpectedConditions" on the element to be located where as In Explicit Wait, we need to specify "ExpectedConditions" on the element to be located

=>It is recommended to use when the elements are located with the time frame specified in implicit wait where as It is recommended to use when the elements are taking long time to load and also for verifying the property of the element like(visibilityOfElementLocated, elementToBeClickable,elementToBeSelected)