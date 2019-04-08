> A Page Object is not about the HTML but about the application use cases

> If you have WebDriver APIs in your test methods, You're Doing It Wrong. -- Simon Stewart.

## What problem?
- Brittle: Unit Tests interacting with HTML elements directly are brittle and susceptible to UI changes.
- Reuse: Unit tests duplicate code to drive complex widgets.

## Page Objects to the rescue
- Encapsulate: Page Objects encapsulate all the HTML complexity
- Application API: Expose an API that only deals with the services provided of the page
- Reuse: the code to drive the page and widgets are encapsulated in one spot. Changes to UI are handled in one spot.
- BDD: Excellent fit for Cucumber tests


## Best practice
- Public methods represent the services that the page offers
- Try not to expose the internals of the page
- A page object should not have any assertions. One exception might be when construction the page check the correct page is loaded.
- Complex pages should be broken down into smaller page objects
- When you navigate you should return the a page object for the next page
- Pass the concrete widget test. If the concrete widget on a page changes the Page Object API should not change.

## References
- https://martinfowler.com/bliki/PageObject.html
- https://www.pluralsight.com/guides/getting-started-with-page-object-pattern-for-your-selenium-tests
- https://seleniumjava.com/2017/05/20/correct-and-incorrect-ways-of-creating-page-object-classes/
- https://github.com/SeleniumHQ/selenium/wiki/PageObjects
- https://mestachs.wordpress.com/2012/08/13/selenium-best-practices/

