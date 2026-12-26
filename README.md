# Amazon Test Automation

Automated black-box UI tests for [amazon.com.tr](https://www.amazon.com.tr/), written in Java with Selenium WebDriver and JUnit 5. The tests open a real Chrome window and use the site the way a customer would: searching, browsing categories, filtering results, signing in and managing the cart.

Built as a team project for *SE 2226 Software Quality Assurance and Testing* at Yaşar University (Spring 2025).

## What is tested

| Area | Examples |
| --- | --- |
| **Search and browsing** | Searches for five different terms, category navigation, product detail pages, filters |
| **Cart** | Adding products, opening the cart, cart limits |
| **Accounts** | Login, invalid e-mail and password, registration form fields and error messages, wishlist |
| **Layout** | Phone, tablet and desktop window sizes, scrolling, multiple tabs |
| **Performance** | The home page must load in under 10 seconds |
| **Page checks** | URLs and page titles |

Search, category and layout tests are parameterized, so one test method runs with several inputs.

## How the tests were designed

We had no access to Amazon's source code, so we used black-box techniques. We wrote use cases and decision tables first, then turned them into automated end-to-end tests. The results are in the [test completion report](QATesting/Test%20Completion%20Report.pdf).

## Project structure

```
QATesting/
├── Test Completion Report.pdf
├── SE 2226 Software Quality Assurance and Testing .pdf   presentation slides
└── TwitterTest/                                          IntelliJ project
    ├── Tests/
    │   ├── AmazonTest.java                    main test suite
    │   ├── AmazonTestUtilsCoverageTest.java   registration, wishlist, invalid input and limits
    │   └── SetupTest.java                     opens the home page
    └── src/
        ├── AmazonTestUtils.java               shared page actions used by the tests
        ├── AmazonAdvancedTest.java            second suite, shares most tests with AmazonTest
        ├── TestRunner.java                    runs test classes and prints a summary
        └── Main.java                          entry point for the runner
```

The project folder is named `TwitterTest`, but all the tests are for Amazon.

## Running the tests

**Requirements:** a recent JDK (the project is set to JDK 23), Google Chrome and IntelliJ IDEA. Selenium downloads the matching ChromeDriver by itself.

1. Clone the repository:
   ```bash
   git clone https://github.com/EnisAy35/QATesting.git
   ```
2. Open the `QATesting/TwitterTest` folder in IntelliJ IDEA and let it load the Selenium and JUnit libraries.
3. Right-click `Tests/AmazonTest.java` and choose **Run**.

The login test needs an Amazon account and waits 30 seconds so that you can complete a robot check by hand.

## Known limitations

- The tests run against the live site, so a change to Amazon's pages, a pop-up or a robot check can make them fail.
- `AmazonTestUtilsCoverageTest` prints its results to the console instead of using JUnit assertions, so read its output to see what passed.
- `AmazonAdvancedTest` and `AmazonTest` overlap.

## Tech stack

Java · Selenium WebDriver 4 · JUnit 5 · ChromeDriver · IntelliJ IDEA

## Team

Elif Andibay ([@elctual](https://github.com/elctual)) · Enis Ay ([@EnisAy35](https://github.com/EnisAy35)) · Deniz Kılıçoğlu · Dmitrii Kobin

*This is a student project and is not affiliated with Amazon.*
