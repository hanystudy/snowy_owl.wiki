In recent years, many professionals ([Martin Fowler](https://martinfowler.com/bliki/TestPyramid.html) and [developers in Google](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)) advocate the test pyramids for test automation strategy. The basic idea behind this just claims more unit test(7), appropriate integration test(2), and fewest End-to-End test(1). Today, most teams just follow this rule while they are taking care of the quality of their product.

Nevertheless, End-to-End tests are rarely getting significantly improved. Take Web platform as example, we have Web drivers, Web APIs, Page Objects, and even BDD frameworks in hand, but End-to-End is still really hard to maintain. Below are most possible reasons to this problem I've ever seen:

### Business & UI change rapidly

This is definitely true for any project in initiate stage. Too much rework on End-to-End tests will do harm to business value of the product. 

### Tedious to write

There are many trivial steps for End-to-End test. To mimic user behavior on Web page, you always need to write End-to-End test step by step, not to speak of user actions in embedded iframe and locating UI widget of front end structure which is in continuous growing complexity. 

### Time consuming to run, and sometimes unstable

End-to-End tests costs the most time duration, and should be extremely unstable for some Web UI which is not implemented efficiently.

Unfortunately, our problem ahead is a product with proper unit test coverage but end-to-end in mature stage, which is requested to perform continuous delivery for further feature development. How can we do fast regression before every release and make sure online risk as low as possible? Answer is more End-to-End tests.

As I mentioned previously, kits of End-to-End testing are far from enough. For example, rare kits could help us write clean code for End-to-End tests, which is proved important to maintainability. Other benefit we want is like separation of concerns, fast fail and rerun particular test to verify. That makes me build this kit [snowy_owl](https://github.com/hanystudy/snowy_owl).

