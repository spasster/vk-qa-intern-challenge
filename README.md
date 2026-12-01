# vk-qa-intern-challenge

Test task for an AQA intern position at Uchi.ru: end-to-end tests for the "Help" support widget on the [uchi.ru](https://uchi.ru) home page, written with Playwright and TypeScript.

The browser opens the site and clicks the widget the way a user does.

## Tests

- `opens`: the widget opens. It was in the original repository.
- `has correct title`: the first popular article, the "Написать нам" (Write to us) button, and the header text "Связь с поддержкой" (Contact support). It was in the original repository.
- `closes`: the widget closes with the cross button. This test was written from scratch.

## Changes to the original tests

The two original tests failed. Selectors and the order of actions were fixed for the current home page.

- Tests run in the system Chrome (`channel: 'chrome'` in `playwright.config.ts`).
- Before the page opens, the cookie `ab_mainpage_redesign=a` is set. Without it the home page sometimes opens in a redesign that has no widget.
- The page is opened with `domcontentloaded`: the full `load` event on uchi.ru often does not fire.
- The cookie banner is closed with the visible "ОК" button. There are two such buttons on the page, and the banner appears with a delay.
- The click on "Помощь" (Help) waits until `window.supportWidget` exists. Otherwise an empty shell with a spinner and no articles opens.
- The list of popular articles is not read in advance with `.all()`. The first item is clicked once it is visible.
- "Написать нам" is no longer found by `[class^=btn]`: that selector also matched the article rating buttons. It is now the button with the text "Написать нам".
- The title is checked with `toHaveText` instead of a single `textContent()` snapshot.
- The close button is found as `button[class^=closeBtn]`. A `div` next to it has the same class prefix. The added `closes` test needs this selector.

## Getting started

Requires [Node.js and npm](https://nodejs.org/en/download) (`.nvmrc`: 22.14) and Google Chrome. Playwright's bundled Chromium does not load the support widget, so the tests run in the system Chrome.

```shell
npm ci
npx playwright test
```

## Project structure

```
playwright.config.ts   Playwright config (system Chrome, base URL, timeouts)
tests/widget.page.ts   page object for the widget
tests/widget.spec.ts   the three tests
```
