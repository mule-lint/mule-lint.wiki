Checking and handling of case is some what a difficult problem. When mule-lint started out as a small hobby project, this was the first and most often requested feature. This feature was not addressed due to its complexity and time thought it would take to incorporate a good enough feature. Mule Lint does have basic support for camel casing, but with some decent guard rails to help facilitate the feature. As more feedback is provided by the community and information on how this is used or needed, then further refinement will definitely take place.

The difficulty in checking for correct casing has [been answered](https://stackoverflow.com/questions/2632757/check-for-naming-convention-in-java) by some. As issues/problems are discovered with the current simplistic approach, then we can address and find better, already built, solutions for this problem space.


## Current Validations
Many of the current validations can be observed and verified by the unit tests ([WordValidator](https://github.com/mule-lint/mule-lint/blob/master/src/test/groovy/org/nuisto/WordValidatorTests.groovy) and [FlowExpectation](https://github.com/mule-lint/mule-lint/blob/master/src/test/groovy/org/nuisto/FlowExpectationTests.groovy))
Given a dictionary defined with the following words:
* product
* products
* low
* slow

The following are some examples of what you can expect to succeed:
* productsSlow
* productSlow
* productsSlow

The following are some examples of what you can expect to fail:
* productlow
* productslow
* product-low
* product_slow

TODO Updated with dash-case examples.

## False Positive or False Negative?

We tried to keep in mind the impacts of hits being a false negative or missing as a false positive. We believe we would rather catch ones that are known to be wrong, rather than the analysis being wrong itself (false negative).
As the community weighs in on this topic, we could change our approach, but this is our current stance.


