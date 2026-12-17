[Skip to the lesson content](#content)

Playwright Field School · with MCP

0 of 0 lessons done

Free self-study course · Playwright 1.65 · November 2026

# Learn Playwright and Playwright MCP, from zero to interview-ready

A guided path from your first test to junior automation interviews. Read the lessons in order, type every example yourself in your own Playwright project, and lock it in with assignments, quizzes and mock interviews. How job-ready you become depends on your prior coding experience and on the independent practice in Parts C and G.

**51**sections **0**practice questions **3**timed mock exams **0**interview answers

00

## How to use this course

Goal: know the plan, so you never wonder what to study next.

This page is the whole course. Your progress (lessons ticked, quiz scores, mistakes, interviews) is saved in this browser only: use the **same browser profile on the same device** to continue. Progress does not move between browsers or devices automatically; use **Export / import progress** below to carry it over.

Paste a progress code

Your progress code (copy it and paste it into the other browser)

### Who this course is for, and where to start

No prior Playwright knowledge is needed. You need a computer (Windows, macOS or Linux), an internet connection, and about an hour a day. Everything used here is free.

| You are… | Start with | Then |
| --- | --- | --- |
| **A student or complete beginner** (never coded, or only a little) | S1 Testing fundamentals → lesson 2 Setup from zero → S2 Programming basics | Part A in order, assignments in Part C, Part D, then the [placement guide](#mf6) and Part G project |
| **A manual tester** | Lesson 2 Setup → S2 Programming basics | Part A, Part C, Part D; S1 is a quick revision |
| **A Selenium or Cypress engineer** | Lessons 1, 4 (reading code), 5 (locators), 8 (auto-waiting), 12 (fixtures) | Part C assignments, Part D, Part F |
| **Already using Playwright** | Part D and the error decoder in Part E | Part B (MCP and agents), Part F, Part G |

Honest expectation: this course covers the technical side of QA automation and SDET roles, from basics to a portfolio project and interview practice. Getting placed also depends on aptitude rounds, communication, and how much you practise on your own, which no course can do for you.

### The learning loop for every lesson

1. **Read** the lesson once without coding.
2. **Type** each example into a new file in your `tests` folder. Do not copy-paste the first time; typing builds memory.
3. **Run** it with `npx playwright test --ui` and watch every step.
4. **Break** it on purpose (wrong text, wrong button name) and read the error. Reading errors is half of the job.
5. **Quiz** yourself in the [Quizzes and mock exams](#m31) section and review your mistakes notebook.
6. Click **Mark lesson done** at the bottom of the lesson.

### Suggested 12-week plan (about 1 hour a day)

New to programming? Add two weeks before Week 1 for S1, setup and S2. Final-year students: see the 16-week plan in the [placement guide](#mf6).

Week 1**Foundations**Lessons 1–5: what Playwright is, setup, first test, reading a line of code, locators.

Week 2**Core skills**Lessons 6–10: actions, assertions, waiting, running, debugging.

Week 3**Structure**Lessons 11–14: organizing tests, fixtures, Page Objects, login reuse.

Week 4**Advanced**Lessons 15–22: API, network mocking, tabs, frames, visual tests, CI.

Week 5**AI layer**Lessons 23–30: MCP, Playwright MCP tools, Test Agents, CLI.

Week 6**Prove it**Assignments A1–A15 without opening solutions; mock exams 1 and 2.

Weeks 7–8**Professional track**Part D: TypeScript, test design, framework, real-world scenarios, data, CI failures.

Weeks 9–10**Build your own**Capstone A15, then the Part G independent challenge as a portfolio project. Keep Part E open as reference.

Weeks 11–12**Interview ready**Part F: live coding against the clock, debugging rounds, mock interviews until you score 80%+.

**Practice websites (free, made for testing)**

`https://the-internet.herokuapp.com`: many small pages (login, checkboxes, dropdowns, frames, alerts, uploads).

`https://demo.playwright.dev/todomvc`: the official Playwright demo app.

`https://www.saucedemo.com`: a shop with login, cart and checkout. The site shows its demo users on the login page.

`https://jsonplaceholder.typicode.com`: a free fake REST API for API tests.

S1

## Software testing fundamentals (asked in every fresher interview)

Goal: know the testing vocabulary and processes that QA interviews, especially campus placements, check before any tool.

### Why testing exists

Testing finds problems before users do and gives the team information about quality and risk. It can show that bugs exist, but it cannot prove that there are none, so testers choose what to test by risk.

### SDLC and STLC

| SDLC (Software Development Life Cycle) | STLC (Software Testing Life Cycle) |
| --- | --- |
| 1. Requirements 2. Design 3. Development (coding) 4. Testing 5. Deployment 6. Maintenance | 1. Requirement analysis (what can be tested?) 2. Test planning (scope, approach, effort, tools) 3. Test case design 4. Test environment setup 5. Test execution and bug reporting 6. Test closure (report, lessons learned) |

Models: **Waterfall** runs the SDLC phases once, in order. **Agile** (for example Scrum) repeats small cycles called sprints, usually 1–4 weeks, with testing inside every sprint. Most teams today work in an Agile way, which is why automation matters: the same features are re-tested every sprint.

### Levels of testing

| Level | What is tested | Usually by |
| --- | --- | --- |
| Unit | One function or class in isolation | Developers |
| Integration | Parts working together (e.g. the app and its API or database) | Developers and testers |
| System | The complete application against requirements, end to end | Testers (Playwright E2E tests live here) |
| Acceptance (UAT) | Does it meet the business need? Ready to release? | Customers, product owners |

### Types of testing

- **Functional**: does it do the right thing? (login, search, checkout)
- **Non-functional**: how well? performance, security, usability, accessibility, compatibility.
- **Smoke**: quick check that a new build's critical features work at all. **Sanity**: quick, focused check after a small change or fix. **Regression**: re-testing existing features to make sure a change didn't break them.
- **Black-box**: tested from the outside, by inputs and outputs, without looking at code. **White-box**: tested with knowledge of the code (e.g. covering every branch). Playwright UI tests are black-box.
- **Manual** vs **automated**: people executing steps vs code executing them. Exploratory testing stays manual; repetitive regression is automated.
- **Positive** (valid input) and **negative** (invalid input) testing.

### Verification vs validation

**Verification**: are we building the product right? (reviews of requirements, design, code against specifications). **Validation**: are we building the right product? (testing the working software against what users need).

### Test scenario vs test case

A **test scenario** is a high-level thing to test: "Check login". A **test case** is a detailed, repeatable check with exact steps and an expected result. One scenario has many test cases.

| Field | Example |
| --- | --- |
| ID | TC_LOGIN_02 |
| Title | Login fails with a wrong password |
| Preconditions | User "tomsmith" exists; on the login page |
| Steps | 1. Enter username tomsmith 2. Enter password "wrong" 3. Click Login |
| Test data | tomsmith / wrong |
| Expected result | Error message "Your password is invalid!" is shown; user stays on the login page |
| Actual result / Status | Filled in during execution: Pass / Fail |

This exact case is Assignment A1 (test 2) in this course, which shows how a written test case becomes a Playwright test.

### Writing a good bug report

- **Title**: short and specific ("Checkout total ignores tax when cart has 2+ items").
- **Environment**: app version, browser and version, OS, test environment URL.
- **Steps to reproduce**: numbered, minimal, with test data.
- **Expected result** and **actual result**.
- **Evidence**: screenshot, video, Playwright trace, logs.
- **Severity** and **priority**.

### Severity vs priority

**Severity** = how bad the impact is on the system (set mainly by testers). **Priority** = how soon it must be fixed (set mainly by product owners / managers).

|  | High priority | Low priority |
| --- | --- | --- |
| **High severity** | Payments fail for every user | App crashes on a rarely used legacy report |
| **Low severity** | Company name misspelled on the home page | Small alignment issue on a settings screen |

### Defect (bug) life cycle

A common flow: **New** → **Assigned** → **Open** (developer working) → **Fixed** → **Retest** → **Closed** (if the fix works) or **Reopened** (if not). Other outcomes: **Rejected** (not a bug), **Duplicate**, **Deferred** (fix later). Exact state names vary between tools such as Jira.

### Where automation fits

Automation does not replace testers; it removes repetitive checking so people can spend time on exploratory testing and on new features. Good candidates are stable, repeated, high-value checks (see lesson D2).

S2

## Programming basics, if you've never coded

Goal: understand the small set of programming ideas that Playwright tests use. Skip this if you already program in any language.

Do this lesson after **Setup from zero** (lesson 2), because you'll run every example inside your Playwright project. Create `tests/basics.spec.ts`, paste one example at a time inside the test body, and run:

terminal

```bash
npx playwright test basics --project=chromium --reporter=list
```

These examples don't open a browser; Playwright just runs the code and shows anything printed with `console.log`. If an `expect` line fails, the test fails and tells you why.

tests/basics.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('my first program', async () => {
  // 1. Variables: names for values. const = won't change, let = can change.
  const course = 'Playwright';
  let lessonsDone = 0;
  lessonsDone = lessonsDone + 1;
  console.log(course, lessonsDone);           // prints: Playwright 1

  // 2. Basic types
  const name: string = 'Asha';                // text
  const age: number = 21;                     // numbers (whole or decimal)
  const isStudent: boolean = true;            // true or false

  // 3. Text: join with a template string
  const greeting = `Hi ${name}, you are ${age}`;
  expect(greeting).toBe('Hi Asha, you are 21');

  // 4. Conditions
  let level: string;
  if (age >= 18 && isStudent) {
    level = 'adult student';
  } else {
    level = 'other';
  }
  expect(level).toBe('adult student');

  // 5. Arrays: ordered lists (positions start at 0)
  const browsers = ['chromium', 'firefox', 'webkit'];
  expect(browsers.length).toBe(3);
  expect(browsers[0]).toBe('chromium');
  browsers.push('msedge');                    // add to the end
  expect(browsers).toContain('msedge');

  // 6. Loops: repeat for each item
  for (const b of browsers) {
    console.log('Testing on', b);
  }

  // 7. Objects: named fields
  const user = { username: 'standard_user', role: 'buyer' };
  expect(user.username).toBe('standard_user');

  // 8. Functions: reusable steps with inputs and an output
  function add(a: number, b: number): number {
    return a + b;
  }
  const double = (n: number) => n * 2;       // arrow function: a short way to write one
  expect(add(2, 3)).toBe(5);
  expect(double(4)).toBe(8);
});
```

### Why tests are full of async and await

Some work takes time: loading a page, waiting for a server. Functions that do such work return a **Promise** ("I'll finish later"). Writing `await` in front makes your code wait for the result before the next line. A function that uses `await` must be marked `async`. That is why every test starts with `async ({ page }) =>` and almost every Playwright line starts with `await`.

add a second test to the same file

```ts
test('waiting for slow work', async () => {
  const slowNumber = () => new Promise<number>(resolve => setTimeout(() => resolve(42), 300));
  const value = await slowNumber();     // waits about 0.3 seconds, then continues
  expect(value).toBe(42);
});
```

**Keep going**

After Part A, lesson D1 (TypeScript for testers) goes deeper: arrays, objects, classes, errors. And every word in every code example on this page is clickable for an explanation.

**Exercise**

Write a function `isPassing(score: number): boolean` that returns true for 70 and above. Check it with `expect` for 69, 70 and 100.

Show solution

tests/basics.spec.ts

```ts
test('passing score', async () => {
  const isPassing = (score: number): boolean => score >= 70;
  expect(isPassing(69)).toBe(false);
  expect(isPassing(70)).toBe(true);
  expect(isPassing(100)).toBe(true);
});
```

Notice the values 69 and 70: testing right around a limit is called boundary value testing, which you'll meet again in Part D.

01

## What Playwright is and why teams pick it

Goal: explain Playwright to anyone in two minutes.

**Playwright** is a free, open-source framework from Microsoft for **end-to-end (E2E) testing** and **browser automation**. It was first released in January 2020 by engineers who had earlier built Puppeteer at Google. It controls real browsers the way a user would: open pages, click, type, upload files, and check the results.

### Key facts to remember

- **Three browser engines** with one API: **Chromium** (Chrome, Edge), **Firefox**, and **WebKit** (the engine behind Safari).
- **Four languages**: JavaScript/TypeScript, Python, Java, and .NET (C#). This course uses TypeScript, which is what `npm init playwright` set up for you.
- **Playwright Test** (`@playwright/test`) is the built-in test runner for JavaScript/TypeScript: parallel runs, retries, reports, fixtures, screenshots, videos and traces, all included. Python, Java and .NET users drive Playwright from their own test frameworks instead (for example pytest with the pytest-playwright plugin, JUnit/TestNG, NUnit/MSTest).
- **Auto-waiting**: before every action, Playwright waits for the element to be ready. This removes most "sleep" calls that make tests flaky.
- **Web-first assertions**: checks like `toBeVisible()` keep retrying until they pass or time out.
- **Isolation**: each test gets a fresh **browser context** (like a new incognito profile), so tests don't leak cookies into each other.
- **Tooling**: Codegen (records your clicks into code), UI Mode, Inspector, Trace Viewer, and a VS Code extension.
- **AI layer**: Playwright MCP, Playwright CLI and Playwright Test Agents let AI assistants drive the browser and write or fix tests (Part B).

### The object model: Browser → Context → Page

In Playwright Test you rarely create these by hand. The runner gives each test a ready `page` inside a fresh `context`.

### Playwright vs Selenium vs Cypress

| Topic | Playwright | Selenium | Cypress |
| --- | --- | --- | --- |
| How it talks to the browser | Direct protocols over one connection | WebDriver (HTTP per command) | Runs inside the browser |
| Browsers | Chromium, Firefox, WebKit | All major, incl. real Safari | Chromium family, Firefox; WebKit experimental |
| Languages | JS/TS, Python, Java, .NET | Java, Python, C#, JS, Ruby… | JS/TS only |
| Waiting | Auto-wait built in | Manual explicit waits | Auto-retry built in |
| Multiple tabs / domains | Yes | Yes | Limited |
| Parallel runs | Free, built in | Needs Grid or framework | Through Cypress Cloud (plan-dependent) or third-party tools |
| Test runner | Included | Bring your own (TestNG, JUnit…) | Included |

**Interview line**

"Playwright is Microsoft's open-source E2E framework. One API drives Chromium, Firefox and WebKit. Auto-waiting and web-first assertions cut flakiness, every test gets an isolated browser context, and the runner includes parallelism, retries, traces and reports."

02

## Setup from zero, on Windows, macOS or Linux

Goal: go from an empty computer to a running Playwright project, and know what every file is for. No prior setup assumed.

### Step 1: Install Node.js

Playwright for TypeScript runs on **Node.js**, a program that runs JavaScript outside the browser. Download the **LTS** version from `https://nodejs.org` and install it with the default options. Playwright 1.65 is tested on Node.js 22, 24 and 26.

### Step 2: Open a terminal

A **terminal** (also called command line or console) is a window where you type commands instead of clicking.

| System | How to open it |
| --- | --- |
| Windows | Press the Windows key, type **cmd**, open **Command Prompt**. Shortcut: in File Explorer, click the address bar of a folder, type `cmd` and press Enter to open a terminal already in that folder. |
| macOS | Press Cmd+Space, type **Terminal**, press Enter. |
| Linux | Open your **Terminal** app (often Ctrl+Alt+T). |
| Any system, inside VS Code | Menu **Terminal → New Terminal**. It opens in the folder VS Code has open. |

Check Node.js is installed (the exact numbers on your machine will differ):

terminal

```bash
node -v     # prints something like v24.x.x
npm -v      # npm comes with Node.js
```

### Five terminal commands you need

| Task | Windows (Command Prompt) | macOS / Linux |
| --- | --- | --- |
| Where am I? | `cd` | `pwd` |
| List files | `dir` | `ls` |
| Make a folder | `mkdir my-tests` | `mkdir my-tests` |
| Go into a folder | `cd my-tests` | `cd my-tests` |
| Go up one level | `cd ..` | `cd ..` |

### Step 3: Install VS Code (recommended editor)

Download Visual Studio Code from `https://code.visualstudio.com`. Then open the **Extensions** panel (the four-squares icon), search for **Playwright Test for VS Code** by Microsoft, and install it. It lets you run, debug and record tests with buttons.

### Step 4: Create your project

terminal

```bash
mkdir my-tests
cd my-tests
npm init playwright@latest
```

The installer asks a few questions. Choose: **TypeScript**; tests folder **tests**; add a GitHub Actions workflow: **yes** (useful later); install browsers: **yes**. It downloads the browsers (a few hundred MB) and ends with **"✔ Success! Created a Playwright Test project at …"** followed by a list of useful commands.

### Step 5: Run the example tests

terminal, inside my-tests

```bash
npx playwright test --list      # shows: Total: 6 tests in 1 file
npx playwright test             # runs them
npx playwright show-report      # opens the HTML report in your browser
```

Why 6? The example file has **2 tests** ("has title" and "get started link"), and the config runs every test in **3 browsers** (chromium, firefox, webkit). The examples visit `playwright.dev`, so you need an internet connection.

### Your project folder, explained

| Item | What it is | Commit to Git? |
| --- | --- | --- |
| `tests/` | Your test files. Any file ending in `.spec.ts` or `.test.ts` is a test file. Starts with `example.spec.ts`. | Yes |
| `playwright.config.ts` | The settings: which browsers, timeouts, base URL, reporters, retries (lesson on configuration). | Yes |
| `package.json` | Project name, scripts, and dependencies (`@playwright/test`). | Yes |
| `package-lock.json` | Exact versions installed, so everyone gets the same ones. | Yes |
| `.github/workflows/playwright.yml` | A ready-made CI pipeline for GitHub (if you said yes). | Yes |
| `.gitignore` | Tells Git which generated folders to skip (the "No" rows below). | Yes |
| `node_modules/` | Downloaded packages. Recreated with `npm install`. | No |
| `test-results/` | Appears after a run: screenshots, videos and traces of failures. | No |
| `playwright-report/` | Appears after a run: the HTML report. | No |

### Useful setup commands

bash

```bash
npx playwright --version                # which version you have
npx playwright install                  # download browsers
npx playwright install --with-deps      # browsers + system libraries (Linux / CI)
npm install -D @playwright/test@latest  # upgrade Playwright…
npx playwright install                  # …then always re-install browsers
```

### Add handy scripts to package.json

package.json (scripts part)

```json
"scripts": {
  "test": "playwright test",
  "test:ui": "playwright test --ui",
  "test:headed": "playwright test --headed",
  "report": "playwright show-report"
}
```

Now `npm test` or `npm run test:ui` works.

### If something goes wrong

| Problem | Fix |
| --- | --- |
| `'node' is not recognized` / `command not found: npx` | Node.js isn't installed or the terminal was opened before installing. Install it, then close and reopen the terminal. |
| Windows PowerShell says running scripts is disabled | Use **Command Prompt** instead of PowerShell (or VS Code's terminal set to Command Prompt). |
| Browser download fails or hangs | Often a company or college network blocking downloads. Try another network, or ask your administrator about proxy settings. |
| `Executable doesn't exist at …` when running tests | Browsers missing for this version: run `npx playwright install`. |
| Tests fail with network errors | The examples need internet access to reach playwright.dev. |

03

## Your first test, line by line

Goal: write, run and read a test without help.

Create `tests/login.spec.ts` and type this:

tests/login.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('user can log in with valid details', async ({ page }) => {
  // 1. Arrange: open the page
  await page.goto('https://the-internet.herokuapp.com/login');

  // 2. Act: fill the form and submit
  await page.getByLabel('Username').fill('tomsmith');
  await page.getByLabel('Password').fill('SuperSecretPassword!');
  await page.getByRole('button', { name: 'Login' }).click();

  // 3. Assert: check the result
  await expect(page.locator('#flash')).toContainText('You logged into a secure area!');
  await expect(page).toHaveURL(/secure/);
});
```

### What each part means

- `import { test, expect }`: `test` declares a test, `expect` makes checks.
- `'user can log in…'`: the test title. Write it as the behavior you expect.
- `async ({ page }) =>`: the test body. `{ page }` is a **fixture**: a ready browser tab that Playwright creates for you and cleans up after.
- `await`: every browser action is asynchronous. **Forgetting `await` is the #1 beginner bug**: the test moves on before the action finishes.
- **Arrange, Act, Assert**: a simple shape that keeps tests readable.

### Run it

bash

```bash
npx playwright test login.spec.ts                       # all browsers in config
npx playwright test login.spec.ts --project=chromium --headed   # watch it in Chrome
npx playwright test --ui                                # visual runner
```

**Exercise 3.1**

Add a second test in the same file: log in with a wrong password and assert that the flash message contains `Your password is invalid!`.

Show solution

solution

```ts
test('wrong password shows an error', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/login');
  await page.getByLabel('Username').fill('tomsmith');
  await page.getByLabel('Password').fill('wrong');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.locator('#flash')).toContainText('Your password is invalid!');
});
```

04

## Read any line of Playwright code like a pro

Goal: understand every word of a line, so you can write new code instead of memorizing old code.

Here is a typical line you will see in real projects. Click each part to see **what it is, why it is there, when to use it, what can replace it, and the usual mistake**.

This exact line works on `https://the-internet.herokuapp.com/login`, whose username box is `<input type="text" name="username" id="username">`.

### What happens when this line runs

1. **Build the locator.** `page.locator(…)` only creates a description. Nothing is searched yet.
2. **Start the action.** `.fill('tomsmith')` asks Playwright to find the element now, and returns a Promise.
3. **Find exactly one element.** Playwright evaluates the XPath in the page. Zero matches: it keeps retrying. Two or more: it throws a strict-mode error.
4. **Wait until it is ready.** For `fill`: visible, enabled, editable, not inert (lesson on auto-waiting).
5. **Fill.** It focuses the input, replaces its value with `tomsmith`, and fires an `input` event so the page's code notices.
6. **Resolve.** The Promise finishes; `await` lets the next line run. If any step can't finish before the timeout, you get a `TimeoutError` with a call log.

### The same action, five ways

| Code | Strategy | Verdict |
| --- | --- | --- |
| `page.getByLabel('Username').fill('tomsmith')` | Accessible label | Best here: what a user sees, survives markup changes |
| `page.getByRole('textbox', { name: 'Username' }).fill('tomsmith')` | Role + accessible name | Also excellent |
| `page.locator('#username').fill('tomsmith')` | CSS id | OK if ids are stable |
| `page.locator('input[name="username"]').fill('tomsmith')` | CSS attribute | Same meaning as the XPath, shorter |
| `page.locator("//input[@name='username']").fill('tomsmith')` | XPath | Works; use when nothing better exists |

### XPath and CSS, decoded

| Part | Meaning |
| --- | --- |
| `//` | Search anywhere in the page (any depth). A single `/` means "direct child". |
| `input` | Element tag name. `*` means any tag. |
| `[@name='username']` | Condition: attribute `name` equals `username`. `@` means attribute. |
| `[contains(@class,'btn')]` | Attribute contains a substring |
| `[text()='Login']`, `[contains(text(),'Log')]` | Element text equals / contains |
| `//div[@id='main']//button` | Any button anywhere inside the div with id main |
| `(//button)[2]` | The second button in the page (XPath counts from 1) |
| `/..` | Go up to the parent element |

| CSS | Meaning |
| --- | --- |
| `#username` | Element with id `username` |
| `.radius` | Element with class `radius` |
| `input[name="username"]` | input whose name attribute equals username |
| `[data-test^="add-to-cart"]` | Attribute starts with (`$=` ends with, `*=` contains) |
| `form button` / `form > button` | Button anywhere inside a form / direct child only |
| `li:nth-child(2)` | An li that is the second child of its parent |

Playwright decides which engine to use by the text: a selector starting with `//` or `..` is treated as XPath; otherwise CSS. You can force one with a prefix: `css=…` or `xpath=…`.

### Locator playground: try selectors on a real mini page

Type a CSS selector or an XPath and see what it matches. It runs in your browser's real selector engines, so the results are exact. (Playwright-only selectors such as `getByRole` or `:has-text()` are not available here; try those in UI Mode.)

Selector

Show this mini page's HTML

HTML

```markup

```

**Playground challenges**

1. Select only the Login button, with CSS and with XPath.
2. Select both inputs with one selector.
3. Select the link whose text is "Forgot password?".
4. Select the second list item.

Show answers

1. `button[type="submit"]` or `//button[@type='submit']`
2. `form input` or `//form//input`
3. `//a[text()='Forgot password?']` (CSS can't match text; in Playwright use `getByRole('link', { name: 'Forgot password?' })`)
4. `ul li:nth-child(2)` or `(//ul/li)[2]`

05

## Locators: finding elements the right way

Goal: pick the most stable locator for any element. This is the most important skill in Playwright.

A **locator** is a description of how to find an element. It is **lazy**: nothing is searched until you act on it or assert, and it is searched again every time. That is why locators survive page re-renders.

### Built-in locators, in the order Playwright recommends

| # | Locator | Use for | Example |
| --- | --- | --- | --- |
| 1 | `getByRole()` | Anything with a role: button, link, textbox, checkbox, heading… | `getByRole('button', { name: 'Save' })` |
| 2 | `getByLabel()` | Form fields with a label | `getByLabel('Email')` |
| 3 | `getByPlaceholder()` | Inputs without a label | `getByPlaceholder('Search')` |
| 4 | `getByText()` | Non-interactive text | `getByText('Welcome back')` |
| 5 | `getByAltText()` | Images | `getByAltText('Company logo')` |
| 6 | `getByTitle()` | Elements with a title attribute | `getByTitle('Close')` |
| 7 | `getByTestId()` | `data-testid` attributes added by developers | `getByTestId('cart-total')` |
| 8 | `locator()` | CSS or XPath, last resort | `locator('#flash')`, `locator('//h2')` |

**Why role first?**

Roles and accessible names are what users and screen readers see. They change much less often than CSS classes, so tests break less. A good habit: "If a user can't see it, don't locate by it."

### Options you will use daily

locators.spec.ts

```ts
page.getByRole('link', { name: 'Checkboxes' });           // name = visible/accessible text
page.getByRole('button', { name: /sign in/i });            // regex, case-insensitive
page.getByText('Login', { exact: true });                  // exact, full-string match
page.getByRole('heading', { level: 2 });                   // h2
page.getByRole('checkbox', { checked: true });             // only checked ones
```

### Narrowing down: chain, filter, pick

ts

```ts
// chain: search inside another locator
const row = page.getByRole('row').filter({ hasText: 'Jane Doe' });
await row.getByRole('button', { name: 'Delete' }).click();

// filter by a child element, or by missing text
page.getByRole('listitem').filter({ has: page.getByRole('heading', { name: 'Pro' }) });
page.getByRole('listitem').filter({ hasNotText: 'Out of stock' });

// pick by position (use rarely: order can change)
page.getByRole('listitem').first();
page.getByRole('listitem').last();
page.getByRole('listitem').nth(2);   // 0-based, so this is the 3rd

// combine
page.getByRole('button').and(page.getByTitle('Subscribe'));
page.getByRole('button', { name: 'New' }).or(page.getByText('Create'));

// count and loop
const items = page.getByRole('listitem');
await expect(items).toHaveCount(3);
for (const item of await items.all()) console.log(await item.textContent());
```

### Strictness

If a locator matches **more than one** element when you act on it, Playwright throws a **strict mode violation** instead of guessing. Fix it by making the locator more specific (filter, chain, exact name), not by blindly adding `.first()`.

### Iframes

ts

```ts
const frame = page.frameLocator('#payment-frame');
await frame.getByLabel('Card number').fill('4242 4242 4242 4242');
```

### Find a locator fast

- Run `npx playwright codegen <url>` and click **Pick locator**, then hover any element.
- In UI Mode, use the locator picker on the DOM snapshot.
- In VS Code, the extension's **Pick locator** button does the same.

**Exercise 4.1**

On `https://the-internet.herokuapp.com/checkboxes`, check the first checkbox and assert both are now checked.

Show solution

solution

```ts
test('check all boxes', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/checkboxes');
  const boxes = page.getByRole('checkbox');
  await boxes.first().check();
  await expect(boxes.nth(0)).toBeChecked();
  await expect(boxes.nth(1)).toBeChecked();
});
```

06

## Actions: clicking, typing, selecting, uploading

Goal: perform any user interaction a manual tester would.

| Action | Code | Notes |
| --- | --- | --- |
| Go to a page | `await page.goto('https://…')` | Waits for the `load` event by default. |
| Click | `await locator.click()` | Options: `{ button: 'right' }`, `{ modifiers: ['Shift'] }`, `{ force: true }` |
| Double-click | `await locator.dblclick()` |  |
| Type into a field | `await locator.fill('text')` | Clears, then sets the value. Use this by default. |
| Type key by key | `await locator.pressSequentially('abc', { delay: 100 })` | Only when the page reacts to each key (autocomplete). |
| Clear a field | `await locator.clear()` |  |
| Press a key | `await locator.press('Enter')` | Combos: `'Control+A'`, `'Shift+Tab'` |
| Checkbox / radio | `await locator.check()` / `uncheck()` | `setChecked(true)` also works. |
| Dropdown | `await locator.selectOption('blue')` | By value or label: `selectOption({ label: 'Blue' })`; multiple: `['red','blue']` |
| Hover | `await locator.hover()` | For menus and tooltips. |
| Focus | `await locator.focus()` |  |
| Upload files | `await locator.setInputFiles('data/cv.pdf')` | Array for several; `[]` clears. |
| Drag and drop | `await src.dragTo(target)` |  |
| Scroll into view | `await locator.scrollIntoViewIfNeeded()` | Actions already scroll for you. |
| Read text | `await locator.textContent()`, `innerText()`, `inputValue()` | For logic only; to check text, use assertions (lesson 7). |

### Example: a dropdown and keyboard

tests/actions.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('choose a dropdown option', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/dropdown');
  const dropdown = page.locator('#dropdown');
  await dropdown.selectOption('2');                  // by value
  await expect(dropdown).toHaveValue('2');
  await dropdown.selectOption({ label: 'Option 1' }); // by visible label
  await expect(dropdown).toHaveValue('1');
});

test('use the keyboard', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/key_presses');
  await page.locator('#target').press('Escape');
  await expect(page.locator('#result')).toHaveText('You entered: ESCAPE');
});
```

### Low-level keyboard and mouse

ts

```ts
await page.keyboard.type('Hello');        // types into the focused element
await page.keyboard.press('Control+A');
await page.mouse.move(100, 200);
await page.mouse.down();
await page.mouse.up();
await page.mouse.wheel(0, 500);           // scroll down 500px
```

**About force: true**

`force` skips non-essential readiness checks. It can hide a real bug (for example a button covered by a popup). Use it only when you understand why the check fails.

07

## Assertions: checking results

Goal: know the difference between auto-retrying and plain assertions and use the right one.

### Auto-retrying (web-first) assertions

These take a **locator** or **page**, must be **awaited**, and keep re-checking until they pass or the expect timeout (5 seconds by default) runs out. Use these for anything on the page.

| Assertion | Passes when |
| --- | --- |
| `toBeVisible()` / `toBeHidden()` | Element is shown / not shown |
| `toBeEnabled()` / `toBeDisabled()` | Control can / cannot be used |
| `toBeChecked()` | Checkbox or radio is checked |
| `toBeEditable()`, `toBeFocused()`, `toBeEmpty()`, `toBeAttached()`, `toBeInViewport()` | As named |
| `toHaveText('x')` | Full text matches (string or regex) |
| `toContainText('x')` | Text contains the substring |
| `toHaveValue('x')` / `toHaveValues([…])` | Input value / multi-select values |
| `toHaveAttribute('href', '/x')` | Attribute value |
| `toHaveClass(/active/)`, `toHaveCSS('color', 'rgb(0, 0, 0)')`, `toHaveId('x')` | Class, computed style, id |
| `toHaveCount(3)` | Locator matches exactly 3 elements |
| `toHaveAccessibleName('x')`, `toHaveRole('button')` | Accessibility checks |
| ``toMatchAriaSnapshot(`…`)`` | Page structure matches a YAML accessibility tree |
| `expect(page).toHaveURL(/dashboard/)` | Page URL |
| `expect(page).toHaveTitle('Home')` | Page title |
| `toHaveScreenshot()` | Looks the same as the saved image (lesson 18) |
| `expect(response).toBeOK()` | API response status is 200–299 |

### Plain (non-retrying) assertions

These check a normal value once, right now. Use them for data you already have, not for the page.

ts

```ts
expect(2 + 2).toBe(4);
expect(user.name).toEqual('Asha');
expect(list).toContain('apple');
expect(price).toBeGreaterThan(100);
expect(text).toMatch(/order #\d+/);
expect(obj).toHaveProperty('id');
expect(value).toBeTruthy();
```

**Classic mistake**

`expect(await locator.textContent()).toBe('Saved')` reads the text **once**. If the page updates 200 ms later, it fails. Write `await expect(locator).toHaveText('Saved')` instead; it retries.

### Useful variations

ts

```ts
// negate
await expect(page.getByText('Loading')).not.toBeVisible();

// custom timeout for one assertion
await expect(page.getByText('Report ready')).toBeVisible({ timeout: 15_000 });

// soft assertion: records the failure but keeps the test running
await expect.soft(page.getByTestId('status')).toHaveText('Active');

// custom message shown in the report
await expect(page.getByRole('alert'), 'error banner should show').toBeVisible();

// poll any async value until it matches
await expect.poll(async () => {
  const res = await page.request.get('https://jsonplaceholder.typicode.com/todos/1');
  return res.status();
}, { timeout: 10_000 }).toBe(200);

// retry a whole block until all assertions inside pass
await expect(async () => {
  const res = await page.request.get('https://jsonplaceholder.typicode.com/posts/1');
  expect(res.status()).toBe(200);
}).toPass({ timeout: 10_000 });
```

08

## Auto-waiting and timeouts

Goal: understand why Playwright rarely needs waits, and fix timeout errors.

### Actionability checks

Before an action, Playwright waits until the element passes the checks that action needs. If they don't pass in time, you get a `TimeoutError`.

| Check | Meaning |
| --- | --- |
| Visible | Non-empty size and not `visibility:hidden`. (`display:none` and zero-size are not visible; `opacity:0` counts as visible.) |
| Stable | Same position and size for two animation frames in a row (not animating). |
| Receives events | The element itself would get the click; no overlay or popup covers it. |
| Enabled | Not disabled (including inside a disabled fieldset or under `aria-disabled=true`). |
| Editable | Enabled and not read-only. |
| Not inert | Not inside an element with the `inert` attribute (for example the page behind an open modal). |

| Action | Checks performed |
| --- | --- |
| `click`, `dblclick`, `check`, `uncheck`, `setChecked`, `tap` | Visible, Stable, Receives events, Enabled, Not inert |
| `hover`, `dragTo` | Visible, Stable, Receives events |
| `fill`, `clear` | Visible, Enabled, Editable, Not inert |
| `selectOption` | Visible, Enabled, Not inert |
| `screenshot` | Visible, Stable |
| `focus`, `press`, `pressSequentially`, `setInputFiles`, `blur`, `dispatchEvent` | None |

### The timeouts and their defaults

| Timeout | Default | Change in config | Change for one call |
| --- | --- | --- | --- |
| Test | 30 s | `timeout: 60_000` | `test.setTimeout(60_000)`, `test.slow()` (×3) |
| Expect (assertions) | 5 s | `expect: { timeout: 10_000 }` | `toBeVisible({ timeout: 10_000 })` |
| Action | none (limited by test timeout) | `use: { actionTimeout: 10_000 }` | `click({ timeout: 10_000 })` |
| Navigation | none (limited by test timeout) | `use: { navigationTimeout: 30_000 }` | `goto(url, { timeout: 30_000 })` |
| Global (whole run) | none | `globalTimeout: 3_600_000` |  |
| `beforeAll` / `afterAll` | same as test timeout |  | `test.setTimeout()` inside the hook |

### Waiting for the right thing

ts

```ts
// GOOD: wait for what the user would see
await expect(page.getByText('Order placed')).toBeVisible();

// GOOD: the click causes navigation and an API call.
// Start both waits BEFORE the click, then await them after.
const urlPromise = page.waitForURL('**/dashboard');
const responsePromise = page.waitForResponse('**/api/orders');
await page.getByRole('button', { name: 'Place order' }).click();
await urlPromise;
const response = await responsePromise;
// (await page.waitForURL(…) on its own line is fine only when the
//  navigation was already triggered earlier.)

// GOOD: wait for an element state when you need it
await page.getByRole('dialog').waitFor({ state: 'hidden' });

// BAD: fixed sleeps make tests slow AND flaky
await page.waitForTimeout(3000);
```

**Pattern to remember**

Start waiting **before** the action that triggers the event (store the promise), then do the action, then `await` the promise. Otherwise the event can happen before you start listening.

09

## Running tests from the command line

Goal: run exactly the tests you want, the way you want.

| Command | What it does |
| --- | --- |
| `npx playwright test` | Run all tests, all projects, headless |
| `npx playwright test tests/login.spec.ts` | One file |
| `npx playwright test login cart` | Files whose path contains "login" or "cart" |
| `npx playwright test tests/login.spec.ts:12` | The test at line 12 |
| `npx playwright test -g "wrong password"` | Tests whose title matches (`--grep`) |
| `npx playwright test --grep @smoke` / `--grep-invert @slow` | By tag / excluding a tag |
| `npx playwright test --project=chromium` | One browser project |
| `npx playwright test --headed` | Show the browser |
| `npx playwright test --ui` | UI Mode: visual runner with time-travel |
| `npx playwright test --debug` | Playwright Inspector, step through |
| `npx playwright test --workers=4` | Number of parallel workers |
| `npx playwright test --retries=2` | Retry failed tests |
| `npx playwright test --repeat-each=10` | Run each test 10 times (find flaky tests) |
| `npx playwright test --last-failed` | Only tests that failed last run |
| `npx playwright test --only-changed` | Only test files changed since the last Git commit |
| `npx playwright test --list` | List tests without running |
| `npx playwright test --shard=1/3` | Run the first third (split across CI machines) |
| `npx playwright test --reporter=html` | Choose a reporter |
| `npx playwright test --update-snapshots` | Re-create screenshot baselines |
| `npx playwright test --trace on` | Record traces for this run |
| `npx playwright show-report` | Open the HTML report |
| `npx playwright show-trace trace.zip` | Open a trace file |
| `npx playwright codegen https://…` | Record actions into test code |

### UI Mode in 60 seconds

- Left: test tree. Click ▶ on a test, file or folder.
- Middle: timeline of actions. Click a step to see the page **before and after** that step.
- Bottom tabs: Locator, Source, Call, Log, Errors, Console, Network, Attachments.
- The eye icon turns on **watch mode**: the test re-runs when you save the file.

10

## Debugging: Inspector, traces and Codegen

Goal: find out why any test failed, on your machine or on CI.

### A debugging routine that always works

1. **Read the error.** It tells you the locator, the expected and received values, and a call log of what Playwright waited for.
2. **Look at the failure screenshot** in the HTML report.
3. **Open the trace** and step through the actions.
4. **Re-run in UI Mode** or with `--debug` and pause where it breaks.

### Tools

- **Inspector**: `npx playwright test --debug` opens a headed browser and a window to step through each action and edit locators live.
- **Pause in code**: put `await page.pause();` where you want to stop, then run with `--headed` or `--debug`.
- **Trace Viewer**: a recording of the test with DOM snapshots per step, console, network, source and errors. Open with `npx playwright show-trace path/to/trace.zip`, from the HTML report, or by dropping the file on `trace.playwright.dev` (it runs in your browser).
- **VS Code**: set breakpoints and click the green ▶ next to a test while holding the debug option, or right-click the triangle and choose Debug Test.
- **Console logs**: `page.on('console', msg => console.log(msg.text()))` prints the page's own console.

### Trace settings

playwright.config.ts

```ts
use: {
  trace: 'on-first-retry',          // default from npm init: trace only when a test is retried
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
}
```

| Trace / video mode | Meaning |
| --- | --- |
| `'off'` | Never record |
| `'on'` | Record every test (slow, big files) |
| `'retain-on-failure'` | Record every run, keep it only when the test fails |
| `'on-first-retry'` | Record only the first retry of a failed test |
| `'on-all-retries'` | Record every retry |
| `'retain-on-first-failure'` | Keep only the first failed run |

Screenshot modes are `'off'`, `'on'`, `'only-on-failure'` and `'on-first-failure'`.

### Codegen: let Playwright write the first draft

bash

```bash
npx playwright codegen https://the-internet.herokuapp.com
npx playwright codegen --device="iPhone 15" https://playwright.dev
npx playwright codegen --save-storage=auth.json https://www.saucedemo.com   # save login state
npx playwright codegen --target=python https://playwright.dev               # other languages
```

Codegen records clicks and typing, and its toolbar can add assertions (visible, text, value). Treat the output as a draft: rename the test, remove noise, and add the checks that matter.

11

## Organizing tests: groups, hooks, tags, steps

Goal: structure a suite so it stays readable at 500 tests.

tests/cart.spec.ts

```ts
import { test, expect } from '@playwright/test';

test.describe('Shopping cart', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://www.saucedemo.com/');
    await page.getByPlaceholder('Username').fill('standard_user');
    await page.getByPlaceholder('Password').fill('secret_sauce');
    await page.getByRole('button', { name: 'Login' }).click();
  });

  test('add one item', { tag: '@smoke' }, async ({ page }) => {
    await test.step('add backpack', async () => {
      await page.locator('[data-test="add-to-cart-sauce-labs-backpack"]').click();
    });
    await test.step('badge shows 1', async () => {
      await expect(page.locator('[data-test="shopping-cart-badge"]')).toHaveText('1');
    });
  });

  test('cart starts empty', async ({ page }) => {
    await expect(page.locator('[data-test="shopping-cart-badge"]')).toHaveCount(0);
  });
});
```

### Hooks

| Hook | Runs | Typical use |
| --- | --- | --- |
| `test.beforeEach` | Before every test in scope | Open the page, log in |
| `test.afterEach` | After every test | Clean up data, extra logging |
| `test.beforeAll` | Once per worker, before the tests in scope | Create shared test data via API |
| `test.afterAll` | Once per worker, after them | Delete that data |

**Watch out**

`beforeAll` runs once **per worker process**, not once per whole run. With 4 workers it can run 4 times. For "once per run" setup, use a setup project (lesson 14) or `globalSetup`.

### Annotations

| Annotation | Effect |
| --- | --- |
| `test.only(…)` | Run only this test (never commit it; `forbidOnly: !!process.env.CI` in config blocks it on CI) |
| `test.skip(…)` or `test.skip(condition, 'reason')` | Don't run |
| `test.fixme(…)` | Known broken; don't run |
| `test.fail(…)` | Expected to fail; the run is green only if it fails |
| `test.slow()` | Triple the timeout |

ts

```ts
test('Safari-only layout', async ({ page, browserName }) => {
  test.skip(browserName !== 'webkit', 'Only relevant on WebKit');
  // …
});

// tags: several at once, then run with --grep @regression
test('checkout', { tag: ['@regression', '@payments'] }, async ({ page }) => { /* … */ });
```

### Data-driven (parameterized) tests

ts

```ts
const users = [
  { name: 'locked_out_user', error: 'Sorry, this user has been locked out.' },
  { name: 'wrong_user',      error: 'Username and password do not match' },
];

for (const u of users) {
  test(`login error for ${u.name}`, async ({ page }) => {
    await page.goto('https://www.saucedemo.com/');
    await page.getByPlaceholder('Username').fill(u.name);
    await page.getByPlaceholder('Password').fill('secret_sauce');
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page.locator('[data-test="error"]')).toContainText(u.error);
  });
}
```

Test titles must be unique, which is why the title includes the user name.

### Serial vs parallel inside a file

ts

```ts
test.describe.configure({ mode: 'serial' });   // run in order; if one fails, the rest are skipped
test.describe.configure({ mode: 'parallel' }); // run tests of this file in parallel
```

Prefer independent tests. Use serial only when tests truly depend on each other.

12

## Fixtures: Playwright's superpower

Goal: understand built-in fixtures and write your own.

A **fixture** is something a test needs (a page, a logged-in user, test data). You ask for it by name in the test's arguments, Playwright sets it up, gives it to you, and tears it down after. Fixtures are only created if a test asks for them.

### Built-in fixtures

| Fixture | What you get | Scope |
| --- | --- | --- |
| `page` | A new tab in a fresh context | test |
| `context` | The fresh BrowserContext for this test | test |
| `browser` | The shared browser instance | worker |
| `browserName` | `'chromium'`, `'firefox'` or `'webkit'` | worker |
| `request` | An `APIRequestContext` for API calls | test |

### Your own fixtures with test.extend

tests/fixtures.ts

```ts
import { test as base, expect, type Page } from '@playwright/test';

type MyFixtures = {
  loggedInPage: Page;
  todoText: string;
};

export const test = base.extend<MyFixtures>({
  // a simple value fixture
  todoText: async ({}, use) => {
    await use('Buy milk');
  },

  // a fixture that depends on another fixture (page)
  loggedInPage: async ({ page }, use) => {
    // setup
    await page.goto('https://www.saucedemo.com/');
    await page.getByPlaceholder('Username').fill('standard_user');
    await page.getByPlaceholder('Password').fill('secret_sauce');
    await page.getByRole('button', { name: 'Login' }).click();
    await use(page);                 // the test runs here
    // teardown (runs after the test, even if it failed)
  },
});

export { expect };
```

tests/inventory.spec.ts

```ts
import { test, expect } from './fixtures';

test('inventory loads', async ({ loggedInPage }) => {
  await expect(loggedInPage.locator('[data-test="title"]')).toHaveText('Products');
});
```

### Fixture options

- `{ scope: 'worker' }`: create once per worker and share across its tests (for expensive things like a database connection). Worker fixtures go in the second type argument: `base.extend<TestFixtures, WorkerFixtures>`.
- `{ auto: true }`: runs for every test even if not requested (logging, checks).
- `{ timeout: 60_000 }`: own timeout for a slow fixture.

tests/fixtures.ts (same file, continued)

```ts
// an automatic fixture: runs for every test that uses this test object
export const test2 = base.extend<{ failOnConsoleError: void }>({
  failOnConsoleError: [async ({ page }, use) => {
    const errors: string[] = [];
    page.on('console', msg => { if (msg.type() === 'error') errors.push(msg.text()); });
    await use();
    expect(errors, 'page console errors').toEqual([]);
  }, { auto: true }],
});
```

**Fixtures vs hooks**

Hooks run for every test in scope; fixtures run only for tests that ask for them, keep setup and teardown in one place, compose (a fixture can use other fixtures), and can be shared across files by importing your custom `test`.

13

## Page Object Model (POM)

Goal: keep locators in one place so a UI change means one edit, not fifty.

A **page object** is a class that represents one page or component. It holds that page's locators and actions. Tests call readable methods like `loginPage.login(user, pass)`.

pages/LoginPage.ts

```ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly username: Locator;
  readonly password: Locator;
  readonly loginButton: Locator;
  readonly error: Locator;

  constructor(page: Page) {
    this.page = page;
    this.username = page.getByPlaceholder('Username');
    this.password = page.getByPlaceholder('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.error = page.locator('[data-test="error"]');
  }

  async goto() {
    await this.page.goto('https://www.saucedemo.com/');
  }

  async login(user: string, pass: string) {
    await this.username.fill(user);
    await this.password.fill(pass);
    await this.loginButton.click();
  }

  async expectError(text: string) {
    await expect(this.error).toContainText(text);
  }
}
```

tests/login-pom.spec.ts

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('locked user sees an error', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('locked_out_user', 'secret_sauce');
  await loginPage.expectError('locked out');
});
```

**Playwright 1.65 gotcha**

Set locators **inside the constructor**, as above. Since 1.65, TypeScript class fields follow `useDefineForClassFields`, so a field written like `readonly btn = this.page.getByRole(…)` together with `constructor(private page: Page)` runs before `page` is assigned and throws "Cannot read properties of undefined".

### Even better: inject page objects as fixtures

tests/pom-fixtures.ts

```ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{ loginPage: LoginPage }>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await use(loginPage);
  },
});
export { expect } from '@playwright/test';
```

### POM rules of thumb

- Page objects hold locators and actions. Keep most assertions in tests, except reusable checks like `expectError`.
- Methods describe user intent (`addToCart`), not mechanics (`clickButton3`).
- Components used on many pages (header, cart badge) get their own small class.

14

## Authentication: log in once, reuse everywhere

Goal: stop logging in through the UI in every test.

After logging in, a browser holds cookies and local storage. Playwright can save that as a JSON file (**storage state**) and load it into new contexts, so tests start already logged in.

### Step 1: a setup test that logs in and saves state

tests/auth.setup.ts

```ts
import { test as setup, expect } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('authenticate', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  await page.getByPlaceholder('Username').fill('standard_user');
  await page.getByPlaceholder('Password').fill('secret_sauce');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.locator('[data-test="title"]')).toHaveText('Products');
  await page.context().storageState({ path: authFile });
});
```

### Step 2: a setup project that runs first

playwright.config.ts (projects part)

```ts
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
    dependencies: ['setup'],
  },
],
```

### Step 3: tests start logged in

tests/inventory2.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('already logged in', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/inventory.html');
  await expect(page.locator('[data-test="title"]')).toHaveText('Products');
});
```

- Add `playwright/.auth` to `.gitignore`; it contains session data.
- A test that must start logged out: `test.use({ storageState: { cookies: [], origins: [] } });`
- Several roles (admin, user): save one file per role and use `test.use({ storageState: '…/admin.json' })` in the files that need it.

15

## API testing with the request fixture

Goal: test a REST API, and use API calls to make UI tests faster.

Playwright can send HTTP requests without opening a browser page. The `request` fixture is an `APIRequestContext`. It has `get`, `post`, `put`, `patch`, `delete`, `head` and `fetch`.

tests/api.spec.ts

```ts
import { test, expect } from '@playwright/test';

const API = 'https://jsonplaceholder.typicode.com';

test('GET a post', async ({ request }) => {
  const response = await request.get(`${API}/posts/1`);
  expect(response.status()).toBe(200);
  await expect(response).toBeOK();               // any 2xx
  const body = await response.json();
  expect(body).toHaveProperty('title');
  expect(body.id).toBe(1);
});

test('POST creates a post', async ({ request }) => {
  const response = await request.post(`${API}/posts`, {
    data: { title: 'Hello', body: 'From Playwright', userId: 1 },   // sent as JSON
  });
  expect(response.status()).toBe(201);
  const body = await response.json();
  expect(body).toMatchObject({ title: 'Hello', userId: 1 });
  expect(body.id).toBe(101);                     // this fake API always returns 101
});

test('unknown post returns 404', async ({ request }) => {
  const response = await request.get(`${API}/posts/99999`);
  expect(response.status()).toBe(404);
  expect(response.ok()).toBeFalsy();
});
```

### Request options

ts

```ts
await request.get(`${API}/comments`, { params: { postId: 1 } });       // ?postId=1
await request.post(`${API}/posts`, {
  headers: { Authorization: 'Bearer my-token' },
  data: { title: 'x' },          // JSON body
  // form: { a: '1' }            // url-encoded form instead
  // multipart: { file: … }      // file upload instead
});
```

### Set a base URL and headers once

playwright.config.ts

```ts
use: {
  baseURL: 'https://jsonplaceholder.typicode.com',
  extraHTTPHeaders: { Accept: 'application/json' },
}
// then in tests: await request.get('/posts/1')
```

### Mixing API and UI

- **Arrange through the API, verify in the UI**: create data with a fast API call, then open the page and check it shows.
- `page.request` shares cookies with the page's context, so calls made with it are logged in if the page is.
- For a standalone client (for example in `beforeAll`): `const api = await playwright.request.newContext({ baseURL })`, and `await api.dispose()` when done.

16

## Network: intercept, mock and wait

Goal: control what the backend returns so you can test any situation.

`page.route(pattern, handler)` intercepts requests whose URL matches the pattern. The handler decides what happens with the `route`:

| Method | Effect |
| --- | --- |
| `route.fulfill({ … })` | Answer with your own response (status, body, json, headers). The server is never called. |
| `route.abort()` | Fail the request (simulate offline, block images or analytics). |
| `route.continue({ … })` | Send it on, optionally with changed URL, headers or body. |
| `route.fetch()` | Get the real response so you can change it, then `fulfill` with the edited version. |
| `route.fallback()` | Pass to the next matching route handler. |

tests/mock.spec.ts

```ts
import { test, expect } from '@playwright/test';

// Run these with --project=chromium: Chromium shows a JSON page as plain text.
test('mock a JSON response', async ({ page }) => {
  await page.route('**/users', route =>
    route.fulfill({ json: [{ id: 1, name: 'Mocked User' }] })
  );
  await page.goto('https://jsonplaceholder.typicode.com/users');
  await expect(page.getByText('Mocked User')).toBeVisible();
});

test('simulate a server error', async ({ page }) => {
  await page.route('**/api/orders', route =>
    route.fulfill({ status: 500, body: 'Internal Server Error' })
  );
  // …open the app and assert the friendly error message is shown
});

test('block images to speed up', async ({ page }) => {
  await page.route('**/*.{png,jpg,jpeg,svg}', route => route.abort());
  await page.goto('https://www.saucedemo.com/');
});

test('change part of a real response', async ({ page }) => {
  await page.route('**/todos/1', async route => {
    const response = await route.fetch();
    const json = await response.json();
    json.title = 'Changed by Playwright';
    await route.fulfill({ response, json });
  });
  await page.goto('https://jsonplaceholder.typicode.com/todos/1');
  await expect(page.getByText('Changed by Playwright')).toBeVisible();
});
```

### Wait for and inspect traffic

ts

```ts
const responsePromise = page.waitForResponse(r => r.url().includes('/api/search') && r.status() === 200);
await page.getByRole('button', { name: 'Search' }).click();
const response = await responsePromise;
expect(await response.json()).toHaveProperty('results');

page.on('request', req => console.log('>>', req.method(), req.url()));
page.on('response', res => console.log('<<', res.status(), res.url()));
```

### Record and replay with HAR

ts

```ts
// first run: record real responses into a file
await page.routeFromHAR('hars/api.har', { url: '**/api/**', update: true });
// later runs (update: false or omitted): answer from the file, no real server needed
```

- Routes on `page` apply to that page; `context.route()` applies to every page in the context, including popups.
- Glob patterns: `*` matches within one path part, `**` matches across parts. You can also pass a RegExp or a function.

17

## Tabs, frames, dialogs, uploads, downloads, emulation

Goal: handle the "tricky" parts of real web apps.

### New tab or popup

ts

```ts
test('new window opens', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/windows');
  const popupPromise = page.waitForEvent('popup');    // start listening first
  await page.getByRole('link', { name: 'Click Here' }).click();
  const popup = await popupPromise;
  await expect(popup.getByRole('heading', { name: 'New Window' })).toBeVisible();
  await popup.close();
});
// any new page in the context: context.waitForEvent('page')
```

### JavaScript dialogs (alert, confirm, prompt)

By default Playwright **dismisses** dialogs automatically. To accept or answer one, register a handler **before** the click.

ts

```ts
test('accept a confirm', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/javascript_alerts');
  page.once('dialog', async dialog => {
    expect(dialog.message()).toBe('I am a JS Confirm');
    await dialog.accept();             // dialog.dismiss() for Cancel
  });
  await page.getByRole('button', { name: 'Click for JS Confirm' }).click();
  await expect(page.locator('#result')).toHaveText('You clicked: Ok');
});
```

### Iframes

ts

```ts
const frame = page.frameLocator('iframe[title="Payment"]');
await frame.getByRole('textbox', { name: 'Card number' }).fill('4242424242424242');
// or from a locator that points at the iframe element:
const frame2 = page.locator('#checkout-frame').contentFrame();
```

### Upload and download

ts

```ts
// upload a real file, or a file made in memory
await page.locator('#file-upload').setInputFiles('data/report.pdf');
await page.locator('#file-upload').setInputFiles({
  name: 'note.txt', mimeType: 'text/plain', buffer: Buffer.from('hello'),
});

// download
const downloadPromise = page.waitForEvent('download');
await page.getByRole('link', { name: 'Export CSV' }).click();
const download = await downloadPromise;
await download.saveAs('downloads/' + download.suggestedFilename());
```

### Several users at once

ts

```ts
test('two users chat', async ({ browser }) => {
  const aliceContext = await browser.newContext();
  const bobContext = await browser.newContext();
  const alice = await aliceContext.newPage();
  const bob = await bobContext.newPage();
  // …alice sends, bob receives
  await aliceContext.close();
  await bobContext.close();
});
```

### Emulation

ts

```ts
import { test, devices } from '@playwright/test';

test.use({
  ...devices['iPhone 15'],          // viewport, user agent, touch, scale
  locale: 'en-IN',
  timezoneId: 'Asia/Kolkata',
  geolocation: { latitude: 12.97, longitude: 77.59 },
  permissions: ['geolocation'],
  colorScheme: 'dark',
});

test('control time', async ({ page }) => {
  await page.clock.setFixedTime(new Date('2026-01-01T10:00:00'));
  await page.goto('https://example.com');
  // page now sees that date and time
});
```

### Screenshots and running JavaScript

ts

```ts
await page.screenshot({ path: 'shots/home.png', fullPage: true });
await page.getByRole('navigation').screenshot({ path: 'shots/nav.png' });
const title = await page.evaluate(() => document.title);   // runs inside the browser
```

18

## Visual comparison (screenshot testing)

Goal: catch layout and styling changes that functional checks miss.

tests/visual.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('login page looks right', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  await expect(page).toHaveScreenshot('login.png', {
    maxDiffPixels: 100,                        // allow tiny differences
    mask: [page.getByPlaceholder('Username')],    // masked areas are painted over (use for dates, ads)
  });
});
```

1. **First run** fails on purpose: there is no baseline yet, so Playwright writes one to a `*-snapshots` folder next to the test.
2. **Next runs** compare a new screenshot with the baseline pixel by pixel, and fail with a diff image if they differ beyond the threshold.
3. **Intended change?** Run `npx playwright test --update-snapshots` and commit the new images.

- Baseline file names include the browser and platform (for example `login-chromium-win32.png`), because fonts and rendering differ across OSes. Generate CI baselines on the same OS as CI, often inside the official Docker image.
- Other options: `maxDiffPixelRatio`, `threshold` (color tolerance per pixel, 0–1), `animations: 'disabled'` (the default for this assertion), `fullPage: true`.
- Element-level: `await expect(page.getByRole('banner')).toHaveScreenshot()`.

19

## playwright.config.ts, explained line by line

Goal: read and change any project's configuration.

playwright.config.ts

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',                 // where test files are
  fullyParallel: true,                // run tests inside files in parallel too
  forbidOnly: !!process.env.CI,       // fail on CI if someone left test.only
  retries: process.env.CI ? 2 : 0,    // retry only on CI
  workers: process.env.CI ? 1 : undefined, // undefined = half your CPU cores
  reporter: 'html',
  timeout: 30_000,                    // per test (this is the default)
  expect: { timeout: 5_000 },         // per assertion (this is the default)

  use: {                              // options for every test
    baseURL: 'https://www.saucedemo.com',  // then page.goto('/') works
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    headless: true,
    viewport: { width: 1280, height: 720 },
    actionTimeout: 10_000,
    testIdAttribute: 'data-test',      // getByTestId() now reads data-test
  },

  projects: [                          // run the same tests in several setups
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit',   use: { ...devices['Desktop Safari'] } },
    { name: 'mobile',   use: { ...devices['Pixel 7'] } },
    { name: 'edge',     use: { ...devices['Desktop Edge'], channel: 'msedge' } },
  ],

  // start your app before tests (for local apps)
  // webServer: { command: 'npm run start', url: 'http://localhost:3000', reuseExistingServer: !process.env.CI },
});
```

**testIdAttribute in action**

The demo shop uses `data-test` attributes. With `testIdAttribute: 'data-test'`, you can write `page.getByTestId('username')` instead of `page.locator('[data-test="username"]')`.

### Override per file or group

ts

```ts
test.use({ viewport: { width: 375, height: 812 } });   // whole file or describe block
```

### Environment variables and secrets

ts

```ts
// npm install -D dotenv, then at the top of playwright.config.ts:
import dotenv from 'dotenv';
dotenv.config();
// in tests: process.env.APP_PASSWORD (keep .env out of Git)
```

20

## Parallel runs, retries and flaky tests

Goal: run fast and diagnose tests that sometimes fail.

### How Playwright runs in parallel

- Tests run in several **worker processes** at once. Default: half of your logical CPU cores; set with `workers` or `--workers`.
- By default, **files** run in parallel and tests **inside a file** run in order in one worker. `fullyParallel: true` spreads individual tests across workers.
- Each worker has its own browser; each test has its own context, so tests don't share cookies.
- If a test fails, its worker is replaced with a fresh one for the next tests.
- **Sharding** splits the suite across machines: `--shard=1/4` … `--shard=4/4`, then `npx playwright merge-reports` combines the blob reports.

### Retries and the "flaky" label

With `retries: 2`, a failed test runs up to 2 more times. A test that fails then passes on retry is reported as **flaky**. Flaky is a warning, not a success. Fix the cause.

| Common cause of flakiness | Fix |
| --- | --- |
| Reading a value once instead of asserting | Use web-first assertions: `await expect(loc).toHaveText()` |
| `waitForTimeout` sleeps | Wait for a real signal: element, URL, response |
| Tests depend on each other or on shared data | Make each test create its own data; avoid serial mode |
| Fragile locators (long CSS, nth-child) | Role, label or test-id locators |
| Listening for an event after triggering it | Create the `waitFor…` promise before the action |
| Animations and real time | `animations: 'disabled'` in screenshots, `page.clock` |
| Slow or unreliable third-party services | Mock them with `page.route` |
| Missing `await` | Turn on the ESLint rule `@typescript-eslint/no-floating-promises` |

To prove a fix, run `npx playwright test my.spec.ts --repeat-each=20 --workers=4`.

21

## Reporters and running in CI/CD

Goal: run your suite automatically on every code change and share results.

### Built-in reporters

| Reporter | Output |
| --- | --- |
| `list` | One line per test. Default when not on CI. |
| `dot` | One character per test. Default on CI (when the `CI` variable is set). |
| `line` | One updating line; prints failures. |
| `failures` | New in 1.65: only failures and retries as they happen, then a summary. |
| `html` | Interactive report folder with traces, screenshots and videos. |
| `json`, `junit` | Machine-readable files for dashboards and CI tools. |
| `github` | Annotations on GitHub Actions. |
| `blob` | For sharded runs; merge later with `merge-reports`. |

ts

```ts
reporter: [
  ['list'],
  ['html', { open: 'never' }],
  ['junit', { outputFile: 'results/junit.xml' }],
],
```

### GitHub Actions

`npm init playwright` can create this for you as `.github/workflows/playwright.yml`:

.github/workflows/playwright.yml

```yaml
name: Playwright Tests
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: lts/*
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps
      - name: Type check (Playwright runs TypeScript but does not type-check it)
        run: npx tsc --noEmit
      - name: Run Playwright tests
        run: npx playwright test
      - uses: actions/upload-artifact@v5
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

Action versions change over time. At the time of writing, `npm init playwright` still generates `@v4` actions, while the Playwright CI documentation shows newer majors (checkout v6, setup-node v6, upload-artifact v5), as used above. Prefer the versions in the current official docs.

### Docker

Microsoft publishes images with browsers and system libraries preinstalled. The tag must match your Playwright version, for example `mcr.microsoft.com/playwright:v1.65.0-noble` (Ubuntu 24.04).

### Other CI systems

Jenkins, Azure Pipelines, GitLab CI and others follow the same four steps: install Node, `npm ci`, `npx playwright install --with-deps`, `npx playwright test`, then publish the report folder.

22

## Best practices from real projects

Goal: write tests a senior reviewer approves on the first pass.

1. **Test user-visible behavior**, not implementation details like CSS classes or function names.
2. **Keep tests isolated.** Each test sets up what it needs and can run alone, in any order.
3. **Prefer user-facing locators**: role, label, text, then test id. CSS and XPath last.
4. **Use web-first assertions** and never fixed sleeps.
5. **Don't test third-party sites you don't control**; mock them.
6. **Log in once** with storage state, not in every test.
7. **Use the API to arrange data**, the UI to verify behavior.
8. **Run across browsers on CI**, and keep traces for failures (`on-first-retry`).
9. **Lint for missing awaits** and keep Playwright up to date (read the release notes before upgrading).
10. **Name tests as behaviors**: "shows an error when the password is wrong", not "test 7".
11. **Use soft assertions** when you want all the problems on a page in one run.
12. **Keep secrets in environment variables**, never in test files.

23

## What MCP is (Model Context Protocol)

Goal: explain MCP clearly to a manager, a developer and an interviewer.

An AI model on its own can only produce text. To **do** things (read files, query a database, drive a browser) it needs tools. **MCP, the Model Context Protocol**, is an open standard that Anthropic introduced in November 2024 for connecting AI applications to tools and data in one common way. Think of it as "USB-C for AI tools": a tool written once as an MCP server works in any MCP-capable app.

### The three roles

- **Host**: the application the user talks to. It runs the model and decides which tool calls to allow.
- **Client**: the connector inside the host, one per server.
- **Server**: a program that offers capabilities. Servers can offer **tools** (actions the model can call), **resources** (data to read) and **prompts** (templates).
- **Transport**: messages use JSON-RPC. Local servers usually talk over **stdio** (the host starts the server as a child process, as the standard `npx @playwright/mcp@latest` config does). Remote servers use HTTP.

### One tool call, step by step

1. On startup the host asks each server for its tool list (name, description, input schema).
2. You type: "Open the login page and sign in as the demo user."
3. The model picks a tool and arguments, e.g. `browser_navigate { url: … }`.
4. The host may ask you to approve, then sends the call to the server.
5. The server performs it with Playwright and returns the result (here, the page snapshot).
6. The model reads the result and decides the next call, until the task is done.

24

## How Playwright MCP sees a page: snapshots and refs

Goal: understand why Playwright MCP is reliable and cheap compared with screenshot-based agents.

**Playwright MCP** (`@playwright/mcp`) is Microsoft's MCP server that gives an AI model browser tools built on Playwright. Instead of sending screenshots, it sends an **accessibility snapshot**: a text tree of the page's roles and names, where every node has a short **ref**.

what the model receives (a snapshot)

```yaml
- heading "todos" [level=1] [ref=e3]
- textbox "What needs to be done?" [ref=e5]
- list [ref=e8]:
  - listitem [ref=e9]:
    - checkbox "Toggle Todo" [ref=e10]
    - text: Buy groceries
```

To act, the model passes the ref as the target, e.g. `browser_click { target: "e10" }`. A target can also be a normal Playwright selector such as `getByRole('button', { name: 'Submit' })`.

### Rules about refs

- Format: `e` plus a number (`e15`); inside iframes it gets a frame prefix (`f1e12`).
- Unique within one snapshot; valid only until the page changes. A stale ref fails with a message telling the model to take a new snapshot.
- Most tools return a fresh snapshot after each action, so the model always sees the current state.
- `browser_find` searches the snapshot for text or a regex and returns only matching parts, which saves tokens on big pages.

### Snapshots vs screenshots

|  | Accessibility snapshot | Screenshot (vision) |
| --- | --- | --- |
| Data sent | Text | Image |
| Cost | Low | High (image tokens) |
| Precision | Exact element by ref | Guessing x,y coordinates |
| Needs a vision model | No | Yes |
| Best for | Normal web apps | Canvas, charts, games, image-heavy pages |

Coordinate tools are available as an opt-in **vision** capability (lesson on configuration).

**Link to Part A**

The snapshot is built from the same accessibility tree that `getByRole` uses. If your app is accessible, both your tests and AI agents find elements easily. If buttons have no names, both struggle.

25

## Install and configure Playwright MCP

Goal: set it up in any client and tune it with options.

### Standard config (works in most clients)

JSON

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

| Client | Where it goes |
| --- | --- |
| Claude Desktop (Windows) | `%APPDATA%\Claude\claude_desktop_config.json`, or Settings → Desktop app → Extensions → Edit config. Fully quit and reopen after saving. |
| Claude Desktop (macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Claude Code | `claude mcp add playwright npx @playwright/mcp@latest` |
| VS Code | MCP settings, or `code --add-mcp '{"name":"playwright","command":"npx","args":["@playwright/mcp@latest"]}'` |
| Cursor | Settings → MCP → Add new MCP Server, command `npx @playwright/mcp@latest` |

**Windows tip**

If a client can't find `npx`, run it through the command shell: `"command": "cmd"`, `"args": ["/c", "npx", "-y", "@playwright/mcp@latest"]`. Merge the `mcpServers` key into an existing config file at the top level; don't replace other settings.

### Most useful options (add to the args list)

| Option | Effect |
| --- | --- |
| `--headless` | No visible window (default is headed) |
| `--browser=firefox` | `chrome` (default), `firefox`, `webkit`, `msedge` |
| `--device="iPhone 15"`, `--viewport-size=1280x720` | Emulation |
| `--isolated` | Keep the profile in memory only; nothing saved between sessions |
| `--user-data-dir=<path>` | Use a specific browser profile folder |
| `--storage-state=auth.json` | Start an isolated session already logged in |
| `--extension` | Connect to your running Chrome/Edge through the Playwright browser extension |
| `--caps=testing,storage` | Turn on extra tool groups (next lesson) |
| `--secrets ./.secrets` | Dotenv file; matching values are hidden from the model's view and placeholders are replaced when typing |
| `--allowed-origins` / `--blocked-origins` | Limit which sites the browser may request |
| `--codegen=typescript` | Language of the code shown after each action (`python`, `java`, `csharp`, `none`) |
| `--test-id-attribute=data-test` | Attribute used for test ids |
| `--timeout-action=5000`, `--timeout-navigation=60000` | Timeouts (these are the defaults) |
| `--port 8931` | Run as a standalone HTTP server; clients then use `"url": "http://localhost:8931/mcp"` |
| `--config=config.json` | Load all settings from a JSON file |

Options can come from a config file, environment variables (for example `PLAYWRIGHT_MCP_HEADLESS`) or command-line arguments; command-line arguments win.

**Security**

The origin lists, the secrets file and file-access limits are convenience guards, not a security boundary. Rely on your client's tool-approval settings, and don't point an AI-driven browser at accounts or data you can't afford to have changed.

26

## Playwright MCP tools reference

Goal: know what the model can do, and which tool groups to enable.

### Core tools (always on)

| Tool | Does | Same idea in Playwright code |
| --- | --- | --- |
| `browser_navigate` | Open a URL | `page.goto()` |
| `browser_navigate_back` | Go back | `page.goBack()` |
| `browser_snapshot` | Accessibility snapshot | `locator.ariaSnapshot()` |
| `browser_find` | Search the snapshot |  |
| `browser_click`, `browser_hover`, `browser_drag` | Mouse actions | `click()`, `hover()`, `dragTo()` |
| `browser_type`, `browser_press_key` | Typing and keys | `fill()`, `press()` |
| `browser_fill_form` | Several fields at once | several `fill()` calls |
| `browser_select_option` | Dropdowns | `selectOption()` |
| `browser_file_upload`, `browser_drop` | Files | `setInputFiles()` |
| `browser_handle_dialog` | Accept or dismiss dialogs | `dialog.accept()` |
| `browser_wait_for` | Wait for text or time | `expect(…).toBeVisible()` |
| `browser_take_screenshot` | Screenshot | `page.screenshot()` |
| `browser_evaluate` | Run JavaScript in the page | `page.evaluate()` |
| `browser_run_code_unsafe` | Run an arbitrary Playwright code snippet (see the warning below) |  |
| `browser_console_messages` | Read console output | `page.on('console')` |
| `browser_network_requests`, `browser_network_request` | List / inspect requests | `page.on('request')` |
| `browser_tabs` | List, open, select, close tabs | `context.pages()` |
| `browser_resize`, `browser_close` | Window size, close | `setViewportSize()`, `close()` |

**Security: browser_run_code_unsafe**

This tool runs arbitrary JavaScript in the MCP server process on your machine. Its own description calls it remote-code-execution-equivalent. Use Playwright MCP only with AI clients you trust, keep tool-approval prompts on, and never expose an MCP server (for example in `--port` HTTP mode) to untrusted clients or networks. Origin lists and secrets redaction do not isolate you from this tool.

### Optional capability groups (`--caps=…`)

| Capability | Adds |
| --- | --- |
| `testing` | `browser_verify_element_visible`, `browser_verify_text_visible`, `browser_verify_list_visible`, `browser_verify_value`, `browser_generate_locator` |
| `network` | `browser_route`, `browser_route_list`, `browser_unroute`, `browser_network_state_set` (offline) |
| `storage` | Cookies, localStorage, sessionStorage tools; `browser_storage_state` / `browser_set_storage_state` |
| `devtools` | Tracing, video, recording your actions as code, highlighting |
| `vision` | Coordinate mouse tools (needs a vision model) |
| `pdf` | `browser_pdf_save` |
| `config` | `browser_get_config` |

Why not enable everything? Each tool's description is sent to the model. Fewer tools means lower cost, faster answers and fewer wrong tool choices. A good testing setup is `--caps=testing,storage`.

Tool sets grow with new releases; your client's tool list (or the official docs) is the source of truth for your installed version.

27

## Working with Playwright MCP day to day

Goal: get reliable results from an AI agent and turn them into real tests.

### Good prompts are specific

| Weak prompt | Strong prompt |
| --- | --- |
| "Test my site." | "Open https://www.saucedemo.com, log in as the standard demo user, add the backpack to the cart, complete checkout with any name and postcode 560001, and tell me the order total and the confirmation heading." |
| "Check the login." | "On the login page, try an empty username, a wrong password and a locked user. For each, report the exact error text." |
| "Write a test." | "Do the checkout flow above, then write a Playwright Test in TypeScript using getByRole/getByPlaceholder locators and web-first assertions, with a Page Object for the login page." |

### The most productive workflow: explore, then generate

1. Ask the agent to **explore** a flow with MCP and report what it saw.
2. Ask it to **write a Playwright test** for that flow (MCP shows the Playwright code for each action it took, which helps).
3. **Save** the test in your project and **run** it with `npx playwright test`.
4. **Review** it like a senior: locators, assertions, no sleeps, independent test.

**Key idea**

MCP is for exploring and generating. The **test suite** is what runs on CI: it is fast, free to run and repeatable. Don't use an AI agent as your regression suite.

### Logged-in sessions

- The default profile is kept between sessions, so a login may persist. Use `--isolated` for a clean browser each time.
- Combine `--isolated --storage-state=auth.json` to start clean but logged in (generate `auth.json` with your setup test or `npx playwright codegen --save-storage=auth.json`).
- Never paste real passwords into prompts. Use `--secrets` or a storage state.

### Limits to be honest about

- The model can misread a page or take a wrong step; always check results.
- Each step costs model tokens and time, so long flows are slower than a test run.
- CAPTCHAs and bot protection are designed to stop automation.
- Results may vary between runs; a coded test is deterministic.

28

## Playwright Test Agents: planner, generator, healer

Goal: know the built-in AI agents introduced in Playwright 1.56 and how they fit together.

| Agent | Input | Output |
| --- | --- | --- |
| **Planner** | A request ("plan guest checkout"), a seed test, optionally a requirements document | A Markdown test plan in the `specs/` folder |
| **Generator** | The Markdown plan | Playwright test files; it checks selectors and assertions live in the browser while writing |
| **Healer** | A failing test | A repaired, passing test, or a skipped test if it decides the feature itself is broken |

They can be used alone or in sequence (plan → generate → heal). Under the hood they are agent definitions: instructions plus Playwright MCP tools.

### Set up

bash, in your project folder

```bash
npx playwright init-agents --loop=claude    # Claude Code: creates .claude/agents/ and .mcp.json
npx playwright init-agents --loop=vscode    # VS Code (needs VS Code 1.105 or newer)
npx playwright init-agents --loop=opencode  # OpenCode
npx playwright init-agents --loop=codex     # Codex
npx playwright init-agents --loop=copilot   # GitHub Copilot
```

The 1.65 command accepts these loop values: `claude`, `codex`, `copilot`, `opencode`, `vscode` and `vscode-legacy` (read from the installed package).

- **Seed test** (`seed.spec.ts`): a small test that sets up the environment (fixtures, login). The planner runs it first and uses it as the style example for generated tests.
- Regenerate the definitions after every Playwright upgrade so they get new tools.
- `init-agents` replaces an existing `.mcp.json`; review the changes with Git.

29

## Playwright CLI for agents, and choosing the right tool

Goal: pick between Playwright Test, Codegen, MCP, CLI and Test Agents for any job.

**Playwright CLI** (`npm install -g @playwright/cli`, command `playwright-cli`) gives coding agents the same browser powers as shell commands instead of MCP tools. Output is short and the page snapshot is saved to a file, so it uses fewer tokens. It is headless by default.

bash

```bash
playwright-cli open https://demo.playwright.dev/todomvc --headed
playwright-cli type "Buy groceries"
playwright-cli press Enter
playwright-cli snapshot
playwright-cli screenshot
```

### Which tool when?

| Job | Best tool |
| --- | --- |
| Regression suite on every commit | Playwright Test |
| Quick first draft of a test by clicking | Codegen |
| Ask an AI to explore a site, check something, or draft tests in a chat app | Playwright MCP |
| A coding agent working in a big repo that needs a browser occasionally | Playwright CLI |
| AI-assisted plan → tests → fixes inside your project | Playwright Test Agents |

30

## Hands-on: one full MCP session

Goal: run the complete explore → generate → run loop once yourself.

1. Make sure Playwright MCP shows **Running** in your client's settings.
2. Send: *"Using the Playwright browser, open https://demo.playwright.dev/todomvc, add the todos 'Buy milk', 'Pay bills' and 'Call mom', mark 'Pay bills' as completed, and tell me exactly what the item counter says."*
3. Watch the browser window. Expected answer: the counter says **2 items left**.
4. Send: *"Now write a Playwright Test in TypeScript for exactly that flow, with web-first assertions for the counter and the completed item. Use getByPlaceholder, getByTestId and getByRole."*
5. Save it as `tests/todo-mcp.spec.ts` and run `npx playwright test todo-mcp --project=chromium`. Expected: **1 passed**.
6. Compare it with the reference test in Assignment A7. If yours differs, decide which locators are more stable and why.

31

## Assignments with expected results and solutions

Goal: prove each skill on a real website. Do the task first, compare with the expected result, and open the solution only after trying.

**How to check yourself**

1\. Put each file in `tests/assignments/`. 2. Run the command shown (it uses `--project=chromium --reporter=list` so the output matches). 3. Compare your terminal with **Expected result**. 4. Tick the self-check boxes. 5. If anything differs, read the hint; open the solution last.

The practice sites were checked on 11 November 2026. Public demo sites can change; if a locator stops matching, open the page and use the locator picker.

A1

### Login: success and failure

Beginner · locators, fill, click, assertions · the-internet.herokuapp.com/login

**Task.** Write two tests: (1) log in with username `tomsmith` and password `SuperSecretPassword!` and verify you reach the secure area; (2) log in with a wrong password and verify the error.

**Requirements.** Use `getByLabel` for the fields and `getByRole` for the button. Check the URL, the heading and the flash message in test 1.

run

```bash
npx playwright test assignments/a01 --project=chromium --reporter=list
```

**Expected result**

Terminal ends with `2 passed`. After a successful login the URL ends with `/secure`, the heading is **Secure Area** and the message contains **You logged into a secure area!**. A wrong password shows **Your password is invalid!** and stays on `/login`.

[ ] No `waitForTimeout` anywhere[ ] Every action and web assertion has `await`[ ] I used `toContainText`, not `toHaveText`, for the flash (it also contains a close "×")

Hint

The flash box has id `flash`. Use `toHaveURL(/\/secure$/)` for the URL.

Show solution

tests/assignments/a01-login.spec.ts

```ts
import { test, expect } from '@playwright/test';

test.describe('A1 login', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://the-internet.herokuapp.com/login');
  });

  test('valid user reaches the secure area', async ({ page }) => {
    await page.getByLabel('Username').fill('tomsmith');
    await page.getByLabel('Password').fill('SuperSecretPassword!');
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page).toHaveURL(/\/secure$/);
    await expect(page.getByRole('heading', { name: 'Secure Area', exact: true })).toBeVisible();
    await expect(page.locator('#flash')).toContainText('You logged into a secure area!');
  });

  test('wrong password shows an error', async ({ page }) => {
    await page.getByLabel('Username').fill('tomsmith');
    await page.getByLabel('Password').fill('wrong-password');
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page.locator('#flash')).toContainText('Your password is invalid!');
    await expect(page).toHaveURL(/\/login$/);
  });
});
```

**Why it works.** `beforeEach` removes repetition. `exact: true` stops the heading locator from also matching other headings that contain "Secure Area". Regex URLs ignore the domain part.

A2

### Checkboxes and dropdown

Beginner · check, uncheck, selectOption, toBeChecked, toHaveValue · /checkboxes, /dropdown

**Task.** (1) On `/checkboxes` assert the starting state, then make the first box checked and the second unchecked. (2) On `/dropdown` choose "Option 2" by label and verify the value.

run

```bash
npx playwright test assignments/a02 --project=chromium --reporter=list
```

**Expected result**

`2 passed`. Start state: box 1 **unchecked**, box 2 **checked**. After choosing "Option 2" the select's value is `"2"`.

[ ] I asserted the start state before changing anything[ ] I used `getByRole('checkbox')` with `nth()` rather than CSS

Show solution

tests/assignments/a02-forms.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('toggle checkboxes', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/checkboxes');
  const boxes = page.getByRole('checkbox');
  await expect(boxes).toHaveCount(2);
  await expect(boxes.nth(0)).not.toBeChecked();
  await expect(boxes.nth(1)).toBeChecked();

  await boxes.nth(0).check();
  await boxes.nth(1).uncheck();
  await expect(boxes.nth(0)).toBeChecked();
  await expect(boxes.nth(1)).not.toBeChecked();
});

test('select Option 2', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/dropdown');
  const select = page.locator('#dropdown');
  await select.selectOption({ label: 'Option 2' });
  await expect(select).toHaveValue('2');
});
```

**Why it works.** `check()` does nothing if already checked and verifies the result, so it is safer than `click()`. The dropdown has no label, so an id selector is the most stable choice.

A3

### JavaScript alert, confirm and prompt

Beginner · dialogs · /javascript_alerts

**Task.** Three tests: accept the alert; **dismiss** the confirm; answer the prompt with `Playwright`. Assert the message in each dialog and the result text on the page.

run

```bash
npx playwright test assignments/a03 --project=chromium --reporter=list
```

**Expected result**

`3 passed`. Dialog messages: **I am a JS Alert**, **I am a JS Confirm**, **I am a JS prompt**. Page results: **You successfully clicked an alert**, **You clicked: Cancel**, **You entered: Playwright**.

[ ] The dialog handler is registered before the click[ ] I know that without a handler Playwright dismisses dialogs automatically

Show solution

tests/assignments/a03-dialogs.spec.ts

```ts
import { test, expect } from '@playwright/test';

test.beforeEach(async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/javascript_alerts');
});

test('accept alert', async ({ page }) => {
  page.once('dialog', async dialog => {
    expect(dialog.type()).toBe('alert');
    expect(dialog.message()).toBe('I am a JS Alert');
    await dialog.accept();
  });
  await page.getByRole('button', { name: 'Click for JS Alert' }).click();
  await expect(page.locator('#result')).toHaveText('You successfully clicked an alert');
});

test('dismiss confirm', async ({ page }) => {
  page.once('dialog', async dialog => {
    expect(dialog.message()).toBe('I am a JS Confirm');
    await dialog.dismiss();
  });
  await page.getByRole('button', { name: 'Click for JS Confirm' }).click();
  await expect(page.locator('#result')).toHaveText('You clicked: Cancel');
});

test('answer prompt', async ({ page }) => {
  page.once('dialog', async dialog => {
    expect(dialog.message()).toBe('I am a JS prompt');
    await dialog.accept('Playwright');
  });
  await page.getByRole('button', { name: 'Click for JS Prompt' }).click();
  await expect(page.locator('#result')).toHaveText('You entered: Playwright');
});
```

**Why it works.** A dialog blocks the page until handled. `page.once` handles just the next one; `accept(text)` types the answer into a prompt.

A4

### New window and slow content

Intermediate · popups, auto-waiting · /windows, /dynamic_loading/2

**Task.** (1) Click "Click Here" on `/windows` and verify the new tab's heading. (2) On `/dynamic_loading/2` click Start and verify the text that appears about 5 seconds later, **without any sleep**.

run

```bash
npx playwright test assignments/a04 --project=chromium --reporter=list
```

**Expected result**

`2 passed`. The new tab's heading is **New Window**. After Start, **Hello World!** appears (the page adds it after 5 s).

[ ] I created the popup promise before clicking[ ] I raised the timeout only on the one assertion that needs it

Hint

The default expect timeout is 5 s and the page needs about 5 s, so give that assertion `{ timeout: 10_000 }`.

Show solution

tests/assignments/a04-popup-wait.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('new window', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/windows');
  const popupPromise = page.waitForEvent('popup');
  await page.getByRole('link', { name: 'Click Here' }).click();
  const popup = await popupPromise;
  await expect(popup.getByRole('heading', { name: 'New Window' })).toBeVisible();
  await expect(popup).toHaveURL(/\/windows\/new$/);
});

test('dynamic loading', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/dynamic_loading/2');
  await page.getByRole('button', { name: 'Start' }).click();
  await expect(page.getByRole('heading', { name: 'Hello World!' })).toBeVisible({ timeout: 10_000 });
});
```

**Why it works.** The assertion keeps retrying until the heading exists and is visible, so the test finishes as soon as the text appears, never later.

A5

### Upload a file without a file on disk

Intermediate · setInputFiles with a buffer · /upload

**Task.** Upload a text file named `sample.txt` created in memory, submit, and verify the result page.

run

```bash
npx playwright test assignments/a05 --project=chromium --reporter=list
```

**Expected result**

`1 passed`. The page shows the heading **File Uploaded!** and the uploaded file name **sample.txt**.

[ ] I passed `name`, `mimeType` and `buffer`

Show solution

tests/assignments/a05-upload.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('upload a file', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/upload');
  await page.locator('#file-upload').setInputFiles({
    name: 'sample.txt',
    mimeType: 'text/plain',
    buffer: Buffer.from('hello from playwright'),
  });
  await page.getByRole('button', { name: 'Upload' }).click();
  await expect(page.getByRole('heading', { name: 'File Uploaded!' })).toBeVisible();
  await expect(page.locator('#uploaded-files')).toHaveText('sample.txt');
});
```

**Why it works.** `setInputFiles` sets files directly on the `<input type="file">`, so no OS file dialog opens.

A6

### Read data from a table

Intermediate · filter, chaining, counting · /tables

**Task.** In Example 1 (`#table1`): assert there are 4 data rows; find the row for last name **Doe** and assert its "Due" cell; find John Smith's email.

run

```bash
npx playwright test assignments/a06 --project=chromium --reporter=list
```

**Expected result**

`1 passed`. 4 rows. Doe's Due is **$100.00**. John Smith's email is **jsmith@gmail.com**.

[ ] I found rows by their text with `filter({ hasText })`, not by row number

Show solution

tests/assignments/a06-table.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('table data', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/tables');
  const rows = page.locator('#table1 tbody tr');
  await expect(rows).toHaveCount(4);

  const doeRow = rows.filter({ hasText: 'Doe' });
  await expect(doeRow.locator('td').nth(3)).toHaveText('$100.00');   // columns: Last, First, Email, Due…

  const smithRow = rows.filter({ hasText: 'Smith' }).filter({ hasText: 'John' });
  await expect(smithRow.locator('td').nth(2)).toHaveText('jsmith@gmail.com');
});
```

**Why it works.** Filtering by text finds the right row even if the table is sorted differently. Column positions are used only inside the row.

A7

### TodoMVC: add, complete, filter, clear

Intermediate · getByPlaceholder, getByTestId, counts · demo.playwright.dev/todomvc

**Task.** Add "Buy milk", "Pay bills", "Call mom". Mark "Pay bills" complete. Assert the counter. Open the Completed filter and assert one item. Click "Clear completed" and assert two items remain.

run

```bash
npx playwright test assignments/a07 --project=chromium --reporter=list
```

**Expected result**

`1 passed`. Counter: **2 items left**. Completed filter: 1 item, "Pay bills". After Clear completed: 2 items, "Buy milk" and "Call mom".

[ ] I used `toHaveText([…])` to check a whole list at once[ ] I located the checkbox inside the right item, not by position on the page

Show solution

tests/assignments/a07-todo.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('todo flow', async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');
  const input = page.getByPlaceholder('What needs to be done?');
  for (const todo of ['Buy milk', 'Pay bills', 'Call mom']) {
    await input.fill(todo);
    await input.press('Enter');
  }
  const items = page.getByTestId('todo-item');
  await expect(items).toHaveText(['Buy milk', 'Pay bills', 'Call mom']);

  await items.filter({ hasText: 'Pay bills' }).getByRole('checkbox', { name: 'Toggle Todo' }).check();
  await expect(page.getByTestId('todo-count')).toHaveText('2 items left');

  await page.getByRole('link', { name: 'Completed' }).click();
  await expect(items).toHaveText(['Pay bills']);

  await page.getByRole('link', { name: 'All' }).click();
  await page.getByRole('button', { name: 'Clear completed' }).click();
  await expect(items).toHaveText(['Buy milk', 'Call mom']);
});
```

**Why it works.** This app uses the default `data-testid` attribute, so `getByTestId` works without config. `toHaveText` with an array checks count, order and text in one retrying assertion.

A8

### Login errors with data-driven tests

Intermediate · loops, unique titles · saucedemo.com

**Task.** One loop that creates three tests: empty username, locked user (`locked_out_user` / `secret_sauce`), wrong password for `standard_user`. Assert each error.

run

```bash
npx playwright test assignments/a08 --project=chromium --reporter=list
```

**Expected result**

`3 passed`. Errors contain: **Username is required**; **Sorry, this user has been locked out.**; **Username and password do not match any user in this service**.

[ ] Each generated test has a different title

Show solution

tests/assignments/a08-login-data.spec.ts

```ts
import { test, expect } from '@playwright/test';

const cases = [
  { title: 'empty username', user: '', pass: 'secret_sauce', error: 'Username is required' },
  { title: 'locked user', user: 'locked_out_user', pass: 'secret_sauce', error: 'Sorry, this user has been locked out.' },
  { title: 'wrong password', user: 'standard_user', pass: 'nope', error: 'Username and password do not match any user in this service' },
];

for (const c of cases) {
  test(`login error: ${c.title}`, async ({ page }) => {
    await page.goto('https://www.saucedemo.com/');
    await page.getByPlaceholder('Username').fill(c.user);
    await page.getByPlaceholder('Password').fill(c.pass);
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page.locator('[data-test="error"]')).toContainText(c.error);
  });
}
```

A9

### Page Objects and sorting

Advanced · POM, fixtures, allTextContents · saucedemo.com

**Task.** Create `LoginPage` and `InventoryPage` classes and a custom fixture. Test: log in, sort by "Price (low to high)", and assert the first and last prices; then sort "Name (Z to A)" and assert the first product name.

run

```bash
npx playwright test assignments/a09 --project=chromium --reporter=list
```

**Expected result**

`1 passed`. Low to high: first **$7.99**, last **$49.99**. Z to A: first product **Test.allTheThings() T-Shirt (Red)**.

[ ] Locators are assigned inside constructors[ ] The test file has no raw selectors; they live in page objects

Show solution

tests/assignments/a09-pages.ts

```ts
import { test as base, expect, type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly username: Locator;
  readonly password: Locator;
  readonly submit: Locator;
  constructor(page: Page) {
    this.page = page;
    this.username = page.getByPlaceholder('Username');
    this.password = page.getByPlaceholder('Password');
    this.submit = page.getByRole('button', { name: 'Login' });
  }
  async login(user: string, pass: string) {
    await this.page.goto('https://www.saucedemo.com/');
    await this.username.fill(user);
    await this.password.fill(pass);
    await this.submit.click();
  }
}

export class InventoryPage {
  readonly page: Page;
  readonly sort: Locator;
  readonly prices: Locator;
  readonly names: Locator;
  constructor(page: Page) {
    this.page = page;
    this.sort = page.locator('[data-test="product-sort-container"]');
    this.prices = page.locator('[data-test="inventory-item-price"]');
    this.names = page.locator('[data-test="inventory-item-name"]');
  }
  async sortBy(label: string) {
    await this.sort.selectOption({ label });
  }
}

export const test = base.extend<{ inventory: InventoryPage }>({
  inventory: async ({ page }, use) => {
    await new LoginPage(page).login('standard_user', 'secret_sauce');
    await use(new InventoryPage(page));
  },
});
export { expect };
```

tests/assignments/a09-sort.spec.ts

```ts
import { test, expect } from './a09-pages';

test('sorting', async ({ inventory }) => {
  await inventory.sortBy('Price (low to high)');
  await expect(inventory.prices.first()).toHaveText('$7.99');
  await expect(inventory.prices.last()).toHaveText('$49.99');

  await inventory.sortBy('Name (Z to A)');
  await expect(inventory.names.first()).toHaveText('Test.allTheThings() T-Shirt (Red)');
});
```

**Why it works.** The fixture logs in and hands the test a ready `InventoryPage`. Note that the pages file is not named `.spec.ts`, so it is not run as a test.

A10

### End-to-end checkout with steps

Advanced · test.step, multi-page flow · saucedemo.com

**Task.** Log in, add the backpack, open the cart, start checkout, first try Continue with empty fields (assert the error), then fill the form and finish. Wrap each phase in `test.step`.

run

```bash
npx playwright test assignments/a10 --project=chromium --reporter=list
```

**Expected result**

`1 passed`. Empty form error: **Error: First Name is required**. Overview: **Item total: $29.99**, **Tax: $2.40**, **Total: $32.39**. Final page: URL ends with `/checkout-complete.html` and heading **Thank you for your order!**

[ ] The HTML report shows my step names[ ] I set `testIdAttribute` or used `[data-test=…]` consistently

Show solution

tests/assignments/a10-checkout.spec.ts

```ts
import { test, expect } from '@playwright/test';

test.use({ testIdAttribute: 'data-test' });   // getByTestId reads data-test on this site

test('checkout the backpack', async ({ page }) => {
  await test.step('log in', async () => {
    await page.goto('https://www.saucedemo.com/');
    await page.getByTestId('username').fill('standard_user');
    await page.getByTestId('password').fill('secret_sauce');
    await page.getByTestId('login-button').click();
  });

  await test.step('add backpack and open cart', async () => {
    await page.getByTestId('add-to-cart-sauce-labs-backpack').click();
    await expect(page.getByTestId('shopping-cart-badge')).toHaveText('1');
    await page.getByTestId('shopping-cart-link').click();
    await page.getByTestId('checkout').click();
  });

  await test.step('empty form shows error', async () => {
    await page.getByTestId('continue').click();
    await expect(page.getByTestId('error')).toHaveText('Error: First Name is required');
  });

  await test.step('fill details and review', async () => {
    await page.getByTestId('firstName').fill('Asha');
    await page.getByTestId('lastName').fill('Rao');
    await page.getByTestId('postalCode').fill('560001');
    await page.getByTestId('continue').click();
    await expect(page.getByTestId('subtotal-label')).toHaveText('Item total: $29.99');
    await expect(page.getByTestId('tax-label')).toHaveText('Tax: $2.40');
    await expect(page.getByTestId('total-label')).toHaveText('Total: $32.39');
  });

  await test.step('finish', async () => {
    await page.getByTestId('finish').click();
    await expect(page).toHaveURL(/checkout-complete\.html$/);
    await expect(page.getByTestId('complete-header')).toHaveText('Thank you for your order!');
  });
});
```

A11

### API test suite

Advanced · request fixture · jsonplaceholder.typicode.com

**Task.** Four tests: GET `/posts/1` (status and keys), POST `/posts` (status and returned body), GET `/users` (count and first user's name), GET `/posts/99999` (404). Put the base URL in `test.use`.

run

```bash
npx playwright test assignments/a11 --project=chromium --reporter=list
```

**Expected result**

`4 passed`. Post 1: status 200 with keys `userId`, `id`, `title`, `body`. POST: status 201, returns your data plus `"id": 101`. Users: 10, first is **Leanne Graham**. Unknown post: 404.

[ ] No browser window opened (API tests don't need one)

Show solution

tests/assignments/a11-api.spec.ts

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://jsonplaceholder.typicode.com' });

test('GET post 1', async ({ request }) => {
  const res = await request.get('/posts/1');
  expect(res.status()).toBe(200);
  const body = await res.json();
  expect(Object.keys(body)).toEqual(['userId', 'id', 'title', 'body']);
});

test('POST a post', async ({ request }) => {
  const res = await request.post('/posts', { data: { title: 'Hello', body: 'From Playwright', userId: 1 } });
  expect(res.status()).toBe(201);
  expect(await res.json()).toEqual({ title: 'Hello', body: 'From Playwright', userId: 1, id: 101 });
});

test('GET users', async ({ request }) => {
  const res = await request.get('/users');
  await expect(res).toBeOK();
  const users = await res.json();
  expect(users).toHaveLength(10);
  expect(users[0].name).toBe('Leanne Graham');
});

test('unknown post is 404', async ({ request }) => {
  const res = await request.get('/posts/99999');
  expect(res.status()).toBe(404);
});
```

**Why it works.** A path that starts with `/` is resolved against `baseURL`. `toEqual` compares objects deeply.

A12

### Mock the network

Advanced · page.route, fulfill, abort · jsonplaceholder.typicode.com, saucedemo.com

**Task.** (1) Intercept `/users` and return a single fake user "Mocked User"; open the URL and assert the fake name is shown and the real one is not. (2) Block all `.jpg` images on the shop's inventory page and assert the page still shows "Products".

run

```bash
npx playwright test assignments/a12 --project=chromium --reporter=list
```

**Expected result**

`2 passed`. Page 1 shows **Mocked User** and not **Leanne Graham**. Page 2 shows **Products** with broken product images.

[ ] Routes are set before `goto`

Show solution

tests/assignments/a12-mock.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('mocked users', async ({ page }) => {
  await page.route('**/users', route => route.fulfill({ json: [{ id: 1, name: 'Mocked User' }] }));
  await page.goto('https://jsonplaceholder.typicode.com/users');
  await expect(page.getByText('Mocked User')).toBeVisible();
  await expect(page.getByText('Leanne Graham')).toHaveCount(0);
});

test('shop works without images', async ({ page }) => {
  await page.route('**/*.jpg', route => route.abort());
  await page.goto('https://www.saucedemo.com/');
  await page.getByPlaceholder('Username').fill('standard_user');
  await page.getByPlaceholder('Password').fill('secret_sauce');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.locator('[data-test="title"]')).toHaveText('Products');
});
```

A13

### Log in once with a setup project

Advanced · storageState, project dependencies · saucedemo.com

**Task.** Create a setup file that logs in and saves state, add `setup` and `logged-in` projects to your config, and write a test that opens `/inventory.html` directly and sees "Products".

run

```bash
npx playwright test --project=logged-in --reporter=list
```

**Expected result**

The `setup` project runs first automatically, then your test: `2 passed` (1 setup + 1 test). A file `playwright/.auth/user.json` exists afterwards.

[ ] `playwright/.auth` is in `.gitignore`[ ] The test does not fill the login form

Show solution

tests/assignments/a13.setup.ts

```ts
import { test as setup, expect } from '@playwright/test';

setup('log in and save state', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  await page.getByPlaceholder('Username').fill('standard_user');
  await page.getByPlaceholder('Password').fill('secret_sauce');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.locator('[data-test="title"]')).toHaveText('Products');
  await page.context().storageState({ path: 'playwright/.auth/user.json' });
});
```

playwright.config.ts (add to projects)

```ts
{ name: 'setup', testMatch: /a13\.setup\.ts/ },
{
  name: 'logged-in',
  testMatch: /a13-.*\.spec\.ts/,
  use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
  dependencies: ['setup'],
},
```

tests/assignments/a13-inventory.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('opens inventory already logged in', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/inventory.html');
  await expect(page.locator('[data-test="title"]')).toHaveText('Products');
});
```

**Why it works.** `dependencies` makes Playwright run the `setup` project first. The `logged-in` project loads the saved cookies and storage into every new context.

A14

### MCP: explore, then generate a test

MCP · Playwright MCP in Claude or another client · saucedemo.com

**Task.** Ask your AI client (with Playwright MCP running) to: open the shop, log in as `standard_user`, sort by "Price (high to low)", and report the first product's name and price. Then ask it to write a Playwright Test for that flow. Save and run the test.

**Expected result**

The agent reports **Sauce Labs Fleece Jacket** at **$49.99**. The generated test passes when run with `--project=chromium`.

[ ] I reviewed the generated locators and replaced any fragile ones[ ] The generated test has at least one web-first assertion[ ] I can explain what a snapshot ref is

Show a reference test

tests/assignments/a14-mcp.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('highest price first', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  await page.getByPlaceholder('Username').fill('standard_user');
  await page.getByPlaceholder('Password').fill('secret_sauce');
  await page.getByRole('button', { name: 'Login' }).click();
  await page.locator('[data-test="product-sort-container"]').selectOption('hilo');
  await expect(page.locator('[data-test="inventory-item-name"]').first()).toHaveText('Sauce Labs Fleece Jacket');
  await expect(page.locator('[data-test="inventory-item-price"]').first()).toHaveText('$49.99');
});
```

A15

### Capstone: a small professional suite

Capstone · everything together

**Task.** Build a suite for the demo shop that a team could adopt:

- Config with chromium, firefox and webkit projects, `baseURL`, `testIdAttribute: 'data-test'`, traces on first retry, retries on CI.
- Setup project with storage state; page objects as fixtures. Login tests must start logged out: put `test.use({ storageState: { cookies: [], origins: [] } })` in the login spec, while other tests use the saved state.
- Tests tagged `@smoke` (login, add to cart) and `@regression` (sorting, checkout, errors).
- One API test and one mocked-network test.
- A GitHub Actions workflow that runs the suite and uploads the HTML report.

**Expected result**

`npx playwright test --grep @smoke` runs only smoke tests on all three browsers and passes. `npx playwright test` passes everywhere. A colleague can clone the repo, run `npm ci` and `npx playwright install`, and run it.

[ ] No `test.only`, no sleeps, no hard-coded secrets[ ] `--repeat-each=5` passes (not flaky)[ ] I can explain every line to an interviewer

32

## Quizzes and mock exams

Goal: test your memory regularly so you don't forget. Your scores and mistakes are saved in this browser.

**Topic quiz**Pick one topic and answer all its questions with instant feedback.

**Mock exam 1 · Fundamentals**25 questions · 30 minutes · lessons 1–14

**Mock exam 2 · Advanced + MCP**25 questions · 30 minutes · lessons 15–30 and Part D

**Mock exam 3 · Final**40 random questions from everything · 45 minutes

**Mistakes notebook**Questions you got wrong come back here until you answer them right.

### Your history

| Date | Attempt | Score | Result |
| --- | --- | --- | --- |

Pass mark for mock exams: 70%. Aim to pass each mock twice, a week apart, before an interview.

33

## Glossary: every keyword explained

Goal: look up any word you meet in code. These are the same explanations you get by clicking words in the code examples.

34

## TypeScript for testers

Goal: understand the language under Playwright well enough to write helpers, data-driven tests and page objects without copying.

Playwright tests are ordinary TypeScript. You don't need everything in the language; you need the parts below. Every example is test-flavored, so you can paste it into a spec and run it.

### 1. Promises and async/await, properly

A **Promise** is an object that represents work that finishes later: it ends **fulfilled** (with a value) or **rejected** (with an error). `await` pauses the current `async` function until the Promise settles, then gives you the value or throws the error.

tests/d1-promises.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('sequential vs parallel awaits', async ({ request }) => {
  // sequential: the second call starts after the first finishes
  const post = await request.get('https://jsonplaceholder.typicode.com/posts/1');
  const user = await request.get('https://jsonplaceholder.typicode.com/users/1');

  // parallel: both start now; Promise.all waits for both
  const [p2, u2] = await Promise.all([
    request.get('https://jsonplaceholder.typicode.com/posts/2'),
    request.get('https://jsonplaceholder.typicode.com/users/2'),
  ]);
  expect([post.status(), user.status(), p2.status(), u2.status()]).toEqual([200, 200, 200, 200]);
});
```

**Rule**

Don't run actions on the **same page** in parallel with `Promise.all` (two clicks at once fight each other). Use `Promise.all` for independent work such as API calls, or for "start waiting + trigger" pairs: `await Promise.all([page.waitForURL('**/done'), button.click()])`.

**forEach does not wait**

`items.forEach(async x => await …)` starts everything and moves on immediately. Use `for (const x of items) { await … }` for one-by-one, or `await Promise.all(items.map(async x => …))` for parallel.

### 2. Arrays: map, filter, find, some, every, reduce, sort

tests/d1-arrays.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('prices are sorted low to high', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/tables');
  await page.locator('#table1 th', { hasText: 'Due' }).click();          // sort the column

  const texts = await page.locator('#table1 tbody td:nth-child(4)').allTextContents();
  const prices = texts.map(t => Number(t.replace('$', '')));          // ['$50.00'] -> [50]
  const sorted = [...prices].sort((a, b) => a - b);                    // copy, then sort numbers

  expect(prices).toEqual(sorted);
  expect(prices.every(p => p > 0)).toBe(true);
  expect(prices.some(p => p === 100)).toBe(true);
  expect(prices.find(p => p > 60)).toBe(100);
  expect(prices.filter(p => p === 50)).toHaveLength(2);
  expect(prices.reduce((sum, p) => sum + p, 0)).toBe(251);
});
```

Facts this test relies on (checked on the live page): after sorting by "Due", the column reads $50.00, $50.00, $51.00, $100.00.

**Why compare in code here?**

`allTextContents()` reads once and does not retry, so call it only after the page is stable. If the list loads slowly, first assert something that waits, such as `await expect(rows).toHaveCount(4)`.

### 3. Objects, destructuring, spread, optional chaining

ts

```ts
const user = { name: 'standard_user', role: 'buyer', address: { city: 'Bengaluru' } };

const { name, role } = user;                       // destructuring: take properties into variables
const admin = { ...user, role: 'admin' };          // spread: copy, then override one property
const zip = user.address?.city ?? 'unknown';       // ?. stops if undefined; ?? gives a default

// in tests you already use destructuring every day:
// async ({ page, request }) => { … }   picks page and request out of the fixtures object
```

### 4. Types, interfaces and unions

ts

```ts
interface Credentials { username: string; password: string; }
type Role = 'admin' | 'buyer' | 'guest';             // union: only these three values allowed

interface TestUser extends Credentials { role: Role; expectedError?: string; }  // ? = optional

const lockedUser: TestUser = {
  username: 'locked_out_user',
  password: process.env.DEMO_PASSWORD ?? '',
  role: 'buyer',
  expectedError: 'Sorry, this user has been locked out.',
};

function describeUser(u: TestUser): string {        // parameter and return types
  return `${u.username} (${u.role})`;
}
```

Types catch mistakes before the test runs: misspell `role: 'admn'` and the editor underlines it. Playwright gives you types too: `Page`, `Locator`, `APIRequestContext`, `BrowserContext`.

### 5. Classes and inheritance (for components)

pages/BasePage.ts

```ts
import { type Page, type Locator } from '@playwright/test';

export class BasePage {
  readonly page: Page;
  constructor(page: Page) { this.page = page; }
  async open(path: string) { await this.page.goto(path); }
}

export class FiguresPage extends BasePage {        // inherits page and open()
  readonly figures: Locator;
  constructor(page: Page) {
    super(page);                                   // must call the parent constructor first
    this.figures = page.locator('.figure');
  }
  async hoverUser(index: number) { await this.figures.nth(index).hover(); }
}
```

Keep inheritance shallow (one base class). For reusable widgets, composition is usually clearer: a `Header` component object that pages hold as a property.

### 6. Errors: try/catch/finally and throw

ts

```ts
import { type APIRequestContext } from '@playwright/test';

export async function getJson(request: APIRequestContext, url: string) {
  const res = await request.get(url);
  if (!res.ok()) {
    throw new Error(`GET ${url} failed with ${res.status()}: ${await res.text()}`);   // clear message
  }
  return res.json();
}

// In tests, don't wrap assertions in try/catch to "make them pass":
// a swallowed error hides a real failure.
```

### 7. Modules and paths

- `export` things from one file and `import` them in another, using relative paths (`'../pages/LoginPage'`).
- A file named `*.spec.ts` is a test file; helpers and page objects should **not** end in `.spec.ts`, or the runner tries to run them.
- Prefer named exports (`export class X`) so imports are explicit.

### 8. Small things you'll meet daily

| Syntax | Meaning |
| --- | --- |
| `` `Hello ${name}` `` | Template literal: inserts values into text |
| `a === b` vs `a == b` | Always use `===` (no type conversion) |
| `value!` | Non-null assertion: "trust me, this isn't undefined" (use sparingly) |
| `as const` | Makes a literal read-only and narrowly typed |
| `30_000` | Numeric separator, same as 30000 |
| `x => x * 2` | Arrow function |
| `Number('42')`, `String(42)`, `parseFloat('$5'.slice(1))` | Conversions |
| `Date.now()` | Milliseconds timestamp, handy for unique test data |

**Exercise D1**

On `https://the-internet.herokuapp.com/challenging_dom`, read the table headers and assert they equal `['Lorem', 'Ipsum', 'Dolor', 'Sit', 'Amet', 'Diceret', 'Action']`. Then build an array of the first column's 10 cells and assert every cell starts with `Iuvaret`.

Show solution

tests/d1-exercise.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('challenging DOM table', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/challenging_dom');
  await expect(page.locator('table thead th')).toHaveText(['Lorem', 'Ipsum', 'Dolor', 'Sit', 'Amet', 'Diceret', 'Action']);
  const first = (await page.locator('table tbody tr td:first-child').allTextContents()).map(t => t.trim());
  expect(first).toHaveLength(10);
  expect(first.every(t => t.startsWith('Iuvaret'))).toBe(true);
});
```

Checked on the live page: the first row's first cell is "Iuvaret0". The page's buttons have random ids on each load, which is why we never locate by id there.

35

## Test design: deciding what to automate and which cases to write

Goal: choose test cases with reasons, not by guessing. Interviewers ask "how did you decide what to test?"

### What to automate first

- **High-value, high-frequency flows**: login, search, checkout, the money path.
- **Stable features**: a UI that changes weekly costs more to maintain than it saves.
- **Repetitive checks across browsers or data sets**: machines are good at repetition.
- **Regressions that already escaped once**: a bug found in production gets a test.
- **Not first**: one-off checks, purely visual judgment, features still being designed, CAPTCHA and third-party flows you don't control.

### Test levels and the test pyramid

Many fast unit tests at the bottom, fewer integration/API tests in the middle, few end-to-end UI tests on top. UI tests are the slowest and most expensive to maintain, so cover each business rule at the lowest level that can prove it, and keep E2E for the user journeys that must work end to end. Playwright covers the top two layers: API tests with `request`, and E2E UI tests.

### Suite types

| Suite | Purpose | Typical size and timing | Playwright tag |
| --- | --- | --- | --- |
| Smoke | Is the build alive? Critical paths only. | Minutes, on every deploy | `@smoke` |
| Sanity | Quick check of the area just changed or fixed. | Targeted, after a fix | by file or `-g` |
| Regression | Nothing that used to work is broken. | Full suite, nightly or per PR with sharding | `@regression` |

### Equivalence partitioning (EP)

Split inputs into groups that the system should treat the same way, and test **one value per group**. Example for the demo shop login: (1) valid user, (2) locked user, (3) unknown user, (4) empty username, (5) empty password. Five tests cover the rule set; testing ten different unknown usernames adds nothing.

### Boundary value analysis (BVA)

Bugs cluster at edges. For a rule "quantity 1 to 10", test **0, 1, 10, 11** (just outside, on, on, just outside), and optionally 2 and 9.

ts: BVA as a data-driven test (pattern)

```ts
const qtyCases = [
  { qty: '0',  valid: false },
  { qty: '1',  valid: true  },
  { qty: '10', valid: true  },
  { qty: '11', valid: false },
];
for (const c of qtyCases) {
  test(`quantity ${c.qty} is ${c.valid ? 'accepted' : 'rejected'}`, async ({ page }) => {
    // fill the quantity field with c.qty, submit,
    // then assert the success message or the validation error depending on c.valid
  });
}
```

### Decision tables

When the result depends on combinations of conditions, list every combination in a table and test each row. Example: discount = member? × coupon valid? → 4 rows. This finds the missing combination that developers forgot.

### State transition testing

For things with states (order: created → paid → shipped → delivered; or cancelled), test each valid transition and at least one invalid one (shipping an unpaid order must fail).

### Positive, negative and edge cases

- **Positive**: valid input produces the right result.
- **Negative**: invalid input produces a clear error and no damage (no order created).
- **Edge**: empty, very long, special characters, other languages, leading spaces, double clicks, slow network, back button.

### Risk-based prioritization

Score each feature by **impact if broken** × **likelihood of breaking** (complexity, recent changes, bug history). Automate and run the highest scores first. Say this in interviews: it shows you think about business value, not just coverage.

**Exercise D2**

For `https://the-internet.herokuapp.com/inputs` (a number field), write down the EP groups and BVA values you would test, then automate two of them. Facts: the field has the role `spinbutton`; filling `42` makes its value `"42"`.

Show a sample answer

Groups: positive integers, negative integers, zero, decimals, non-numeric text, empty. This page has no business rule (no min/max), so BVA values are about the input type itself: 0, -1, 1, a very large number. A real form with a rule like "1 to 10" would use 0, 1, 10, 11.

tests/d2-inputs.spec.ts

```ts
import { test, expect } from '@playwright/test';

for (const value of ['42', '-1']) {
  test(`number input accepts ${value}`, async ({ page }) => {
    await page.goto('https://the-internet.herokuapp.com/inputs');
    const input = page.getByRole('spinbutton');
    await input.fill(value);
    await expect(input).toHaveValue(value);
  });
}
```

Note: `fill()` on a number input only accepts text the browser treats as a valid number. Filling letters fails with `locator.fill: Error: Cannot type text into input[type=number]` (checked on this page). To test that the field rejects letters, use `pressSequentially('abc')` and assert the value stays empty.

36

## A professional framework, every file explained

Goal: lay out a repository a team can grow to hundreds of tests, and explain each decision.

### Folder structure

project tree

```bash
my-e2e/
├─ .github/workflows/playwright.yml   # CI pipeline
├─ playwright.config.ts               # projects, env, reporters, retries
├─ tsconfig.json                      # TypeScript settings
├─ eslint.config.mjs                  # lint rules (catches missing await)
├─ package.json / package-lock.json   # dependencies and scripts
├─ .env.example                       # names of required env vars (no real values)
├─ src/
│  ├─ config/env.ts                   # reads and validates environment variables
│  ├─ pages/                          # page objects (one class per page)
│  │  ├─ LoginPage.ts
│  │  └─ InventoryPage.ts
│  ├─ components/Header.ts            # widgets shared by many pages
│  ├─ api/CatalogApi.ts               # API clients used for setup and checks
│  ├─ data/builders.ts                # test data factories
│  └─ fixtures/index.ts               # custom test with all fixtures
└─ tests/
   ├─ setup/auth.setup.ts             # logs in once, saves storage state
   ├─ smoke/login.spec.ts
   └─ regression/checkout.spec.ts
```

### Environment config with validation

src/config/env.ts

```ts
// Reads env vars once and fails fast with a clear message if one is missing.
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable ${name}. See .env.example`);
  return value;
}

export const env = {
  baseURL: process.env.BASE_URL ?? 'https://www.saucedemo.com',
  get username() { return required('APP_USERNAME'); },
  get password() { return required('APP_PASSWORD'); },
  isCI: !!process.env.CI,
} as const;
```

Getters (`get username()`) mean a missing secret only fails the tests that actually need it, not the whole run.

### Config that reads the environment

playwright.config.ts

```ts
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
dotenv.config();                       // loads .env locally; CI injects real env vars

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  reporter: process.env.CI ? [['dot'], ['html', { open: 'never' }], ['junit', { outputFile: 'results/junit.xml' }]] : [['list'], ['html']],
  use: {
    baseURL: process.env.BASE_URL ?? 'https://www.saucedemo.com',
    testIdAttribute: 'data-test',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    { name: 'chromium', use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' }, dependencies: ['setup'] },
    { name: 'firefox', use: { ...devices['Desktop Firefox'], storageState: 'playwright/.auth/user.json' }, dependencies: ['setup'] },
    { name: 'webkit', use: { ...devices['Desktop Safari'], storageState: 'playwright/.auth/user.json' }, dependencies: ['setup'] },
  ],
});
```

### One fixtures file that wires everything

src/fixtures/index.ts

```ts
import { test as base, expect, type Page, type Locator } from '@playwright/test';

export class InventoryPage {
  readonly page: Page;
  readonly title: Locator;
  readonly items: Locator;
  constructor(page: Page) {
    this.page = page;
    this.title = page.getByTestId('title');
    this.items = page.getByTestId('inventory-item');
  }
  async open() { await this.page.goto('/inventory.html'); }
  addToCart(slug: string) { return this.page.getByTestId(`add-to-cart-${slug}`).click(); }
}

type Pages = { inventory: InventoryPage };

export const test = base.extend<Pages>({
  inventory: async ({ page }, use) => {
    const inventory = new InventoryPage(page);
    await inventory.open();
    await use(inventory);
  },
});
export { expect };
```

tests/smoke/inventory.spec.ts

```ts
import { test, expect } from '../../src/fixtures';

test('inventory shows 6 products', { tag: '@smoke' }, async ({ inventory }) => {
  await expect(inventory.title).toHaveText('Products');
  await expect(inventory.items).toHaveCount(6);
});
```

### Test data builders

src/data/builders.ts

```ts
import { randomUUID } from 'node:crypto';

export interface Customer { firstName: string; lastName: string; postalCode: string; }

// Sensible defaults + overrides keep tests short and unique
export function buildCustomer(overrides: Partial<Customer> = {}): Customer {
  const id = randomUUID();                  // random, so parallel workers don't collide
  return { firstName: `Test${id}`, lastName: 'User', postalCode: '560001', ...overrides };
}
// usage: buildCustomer({ postalCode: '' })  -> for the "missing postcode" negative test
```

### Lint and type-check (Playwright runs TypeScript but does not type-check it)

bash

```bash
npm install -D eslint typescript typescript-eslint
npx tsc --noEmit      # type errors
npx eslint tests src  # missing awaits and other mistakes
```

eslint.config.mjs (tested with ESLint 10.14 and typescript-eslint 8.72)

```js
import tseslint from 'typescript-eslint';

export default tseslint.config(
  { ignores: ['playwright-report/**', 'test-results/**', 'node_modules/**'] },
  {
    files: ['**/*.ts'],
    extends: [tseslint.configs.base],
    languageOptions: {
      parserOptions: {
        projectService: true,                // gives the rules type information
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      '@typescript-eslint/no-floating-promises': 'error',  // a missing await
      '@typescript-eslint/await-thenable': 'error',        // await on something that isn't a Promise
    },
  },
);
```

On a test containing `page.goto(…)` and `expect(…).toBeVisible()` without `await`, this config reports both lines as `@typescript-eslint/no-floating-promises` errors (checked in a real run). It needs a `tsconfig.json` in the project.

### Login tests vs logged-in tests

With `storageState` set on the projects, every test starts logged in. Tests of the login page itself must opt out with `test.use({ storageState: { cookies: [], origins: [] } })` at the top of their file, or they would test nothing.

### Design decisions to be able to explain

| Decision | Why |
| --- | --- |
| Page objects created by fixtures | Fresh object per test; tests read like user stories; one place to change locators |
| Setup project for login | Logs in once per run; appears in reports; other projects depend on it |
| API clients for data | Fast, reliable setup and cleanup; UI tests check only UI behavior |
| Env vars validated in one module | Clear error instead of a confusing timeout when a secret is missing |
| Tags for suites | One codebase, different CI jobs (`--grep @smoke`) |
| Traces on first retry | Evidence for CI failures without slowing every run |
| Builders with overrides | Unique data avoids collisions in parallel runs |

37

## Real-world scenarios that trip people up

Goal: handle Shadow DOM, elements that appear and disappear, nested frames, hover menus, drag and drop, downloads, sorting and HTTP auth.

Every page below exists on `the-internet.herokuapp.com`, and every fact in the tests was checked on the live page on 11 November 2026.

### Shadow DOM

Web components can hide their inner HTML in a **shadow root**. Playwright's role, text and CSS locators **pierce open shadow roots automatically**. XPath does not.

tests/d4-shadow.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('shadow DOM', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/shadowdom');
  await expect(page.locator('my-paragraph')).toHaveCount(2);         // the two custom elements
  await expect(page.locator('my-paragraph p')).toHaveCount(2);       // CSS reaches the <p> inside each shadow root
  await expect(page.locator('//my-paragraph//p')).toHaveCount(0);    // XPath does not
  await expect(page.getByText('In a list!')).toBeVisible();
});
```

### Elements that appear, disappear, enable

tests/d4-dynamic-controls.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('dynamic controls', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/dynamic_controls');

  await page.getByRole('button', { name: 'Remove' }).click();
  await expect(page.getByRole('checkbox')).toHaveCount(0);           // waits until it is gone
  await expect(page.getByText("It's gone!")).toBeVisible();
  await expect(page.getByRole('button', { name: 'Add' })).toBeVisible();

  const input = page.locator('#input-example input');
  await expect(input).toBeDisabled();
  await page.getByRole('button', { name: 'Enable' }).click();
  await expect(input).toBeEnabled();                                 // no sleep needed
  await expect(page.getByText("It's enabled!")).toBeVisible();
  await input.fill('now I can type');
});
```

### Nested frames

tests/d4-nested-frames.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('nested frames', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/nested_frames');
  const top = page.frameLocator('frame[name="frame-top"]');
  await expect(top.frameLocator('frame[name="frame-middle"]').locator('#content')).toHaveText('MIDDLE');
  await expect(top.frameLocator('frame[name="frame-left"]').locator('body')).toContainText('LEFT');
  await expect(page.frameLocator('frame[name="frame-bottom"]').locator('body')).toContainText('BOTTOM');
});
```

### Hover-only content

tests/d4-hovers.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('caption appears on hover', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/hovers');
  const first = page.locator('.figure').first();
  await expect(first.getByText('name: user1')).toBeHidden();
  await first.hover();
  await expect(first.getByText('name: user1')).toBeVisible();
  await expect(first.getByRole('link', { name: 'View profile' })).toHaveAttribute('href', '/users/1');
});
```

### Drag and drop

tests/d4-drag.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('swap columns', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/drag_and_drop');
  await page.locator('#column-a').dragTo(page.locator('#column-b'));
  await expect(page.locator('#column-a header')).toHaveText('B');
  await expect(page.locator('#column-b header')).toHaveText('A');
});
```

### Downloads with changing file lists

The download page lists files that other visitors upload, so names change. The robust test downloads whatever the first link is and checks that the saved name matches the link text.

tests/d4-download.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('download the first file', async ({ page }, testInfo) => {
  await page.goto('https://the-internet.herokuapp.com/download');
  const link = page.locator('.example a').first();
  const linkText = (await link.textContent())?.trim() ?? '';
  const downloadPromise = page.waitForEvent('download');
  await link.click();
  const download = await downloadPromise;
  expect(download.suggestedFilename()).toBe(linkText);
  await download.saveAs(testInfo.outputPath(download.suggestedFilename()));   // saved under test-results
});
```

`testInfo` is the second argument of every test; `outputPath()` gives a per-test folder inside `test-results`.

### Sorting a table

See Exercise D1's array lesson: click the header, read the column, compare with a sorted copy.

### HTTP Basic Auth

The browser's username/password popup for Basic Auth is not a page element. Give the credentials to the context instead. The practice site publishes its demo credentials on its home page (user and password: admin).

tests/d4-basic-auth.spec.ts

```ts
import { test, expect } from '@playwright/test';

test.use({ httpCredentials: { username: 'admin', password: 'admin' } });

test('basic auth', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/basic_auth');
  await expect(page.getByText('Congratulations!')).toBeVisible();
});
```

This is the one example in this lesson I did not run myself (it signs in). The success text is what the page is known to show; if it differs, the HTML report will show the actual text.

38

## Test data: unique, isolated and cleaned up

Goal: tests that never collide with each other, even with 8 workers and 3 browsers running at once.

### Rules

1. **Each test creates the data it needs** (through the API when possible) and doesn't depend on another test's data.
2. **Make data unique**: include a timestamp, the worker index or the project name, so parallel tests don't fight over the same record.
3. **Clean up in the fixture's teardown** (code after `await use()`), which runs even when the test fails.
4. **Never rely on order**: a test must pass when run alone with `file:line`.
5. **Read-only shared data** (a product catalog) is fine to share; **mutable** data (a user's cart) is not.

### A data fixture with automatic cleanup

src/fixtures/data.ts

```ts
import { test as base, expect } from '@playwright/test';

type Post = { id: number; title: string };

export const test = base.extend<{ post: Post }>({
  post: async ({ request }, use, testInfo) => {
    // setup: create a unique record through the API
    const title = `e2e-${testInfo.project.name}-${testInfo.workerIndex}-${Date.now()}`;
    const res = await request.post('https://jsonplaceholder.typicode.com/posts', { data: { title, body: 'x', userId: 1 } });
    expect(res.status()).toBe(201);
    const post = (await res.json()) as Post;

    await use(post);                         // the test runs here

    // teardown: always runs, even if the test failed
    await request.delete(`https://jsonplaceholder.typicode.com/posts/${post.id}`);
  },
});
export { expect };
```

The fake API above doesn't really store data (it always answers 201 with id 101 and accepts the delete), which makes it safe for practice. With a real backend, the same pattern creates and removes real records.

### Where data comes from

| Source | Use for |
| --- | --- |
| Builders in code (`buildCustomer()`) | Most data: readable and type-checked |
| JSON or CSV files in the repo | Large tables of cases for data-driven tests (import JSON directly) |
| API setup calls | Records the app must already contain |
| Environment variables | Secrets and environment-specific accounts |
| `testInfo.workerIndex`, `parallelIndex` | Pick a different pre-created test account per worker |

39

## Investigating failures like a senior engineer

Goal: go from a red build to the root cause, methodically.

### The triage routine

1. **Classify**: one test or many? One browser or all? New since which commit? Flaky (passed on retry) or consistent?
2. **Read the error fully**: the assertion, the locator, expected vs received, and the call log (what Playwright waited for).
3. **Open the trace** from the CI report artifact: step through actions; look at the DOM snapshot at the failing step, the network tab (a 500? a slow API?) and the console (a JavaScript error?).
4. **Reproduce locally**: same project, `--repeat-each=20`, `--workers` like CI, same Docker image if needed.
5. **Decide whose bug it is**: product bug (report it, mark `test.fixme` with the ticket), test bug (fix it), environment (data, deploy, network).
6. **Fix the cause, not the symptom**: no added sleeps, no blanket timeout increases, no `force: true` without a reason.

### Failure patterns and what they usually mean

| What you see | Usual cause |
| --- | --- |
| Fails only on CI | Slower machine, different viewport/timezone/locale, missing env var, shared data with other jobs, headless-only behavior |
| Fails only in parallel | Tests share mutable data or accounts; order dependence |
| Fails only in one browser | Real browser difference, or a locator relying on browser-specific markup or timing |
| Passes on retry (flaky) | Race condition: one-time read, waiting for an event too late, animation, slow API |
| Many tests fail at once | Environment down, login/setup project failed, a shared page object locator broke |
| Timeout on click with "element is not stable" / "intercepts pointer events" in the call log | Animation still running / overlay or popup covering the element |

### Reading Playwright 1.65 assertion errors

Assertion failures follow this shape (taken from Playwright 1.65's source):

terminal output (shape)

```bash
Error: expect(locator).toHaveText(expected) failed

Locator: locator('#flash')
Expected string: "You logged into a secure area!"
Received string: "You logged into a secure area! ×"
Timeout: 5000ms

Call log:
  … the steps Playwright retried, one per line …
```

Read it top to bottom: **which assertion**, **which locator**, **what you expected**, **what the page had**, **how long it retried**. Here the fix is `toContainText`, because the element also contains a close "×".

40

## Git, Docker and a complete CI pipeline

Goal: work like a team member: branch, open a pull request, run the suite in the official container, and build a pipeline that blocks bad changes.

### Git workflow for a test repository

bash

```bash
git clone https://github.com/your-org/my-e2e.git   # get the repo
cd my-e2e
git switch -c test/checkout-errors                 # new branch for your change
# …write or change tests…
npx tsc --noEmit && npx eslint tests src && npx playwright test --project=chromium
git add tests/regression/checkout.spec.ts
git commit -m "test: cover checkout validation errors"
git push -u origin test/checkout-errors            # then open a pull request on GitHub
git switch main && git pull                         # later: update your main branch
```

- **One branch per change**, small pull requests, a clear title. Reviewers check locators, assertions, isolation and that CI is green.
- **Merge conflict**: Git marks the clashing lines between `<<<<<<<`, `=======` and `>>>>>>>`. Edit the file to the correct final version, remove the markers, then `git add` the file and `git commit`.
- **Never commit** `.env`, `playwright/.auth`, `test-results`, `playwright-report` or `node_modules`; keep them in `.gitignore`.

### Run the suite in the official Docker image

Microsoft's image contains Node.js, the browsers and their system libraries. The image tag must match your `@playwright/test` version.

bash (macOS / Linux; in Windows PowerShell use ${PWD} instead of "$PWD")

```bash
docker run --rm --ipc=host -v "$PWD":/work -v /work/node_modules -w /work \
  mcr.microsoft.com/playwright:v1.65.0-noble \
  /bin/bash -c "npm ci && npx playwright test"
```

- `--ipc=host` is recommended for Chromium so it doesn't run out of shared memory.
- The extra `-v /work/node_modules` keeps the container's Linux packages separate from your local ones.
- Use this image to generate visual baselines, so screenshots match what CI produces.

### A complete pipeline: checks, smoke, sharded regression, merged report

.github/workflows/e2e.yml

```yaml
name: e2e
on:
  pull_request:
  push:
    branches: [main]

jobs:
  checks:                              # fast feedback first
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npx eslint tests src

  smoke:
    needs: checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test --grep @smoke --project=chromium --fail-on-flaky-tests
        env:
          APP_USERNAME: ${{ secrets.APP_USERNAME }}
          APP_PASSWORD: ${{ secrets.APP_PASSWORD }}

  regression:
    needs: smoke
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shardIndex: [1, 2, 3, 4]
        shardTotal: [4]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }} --reporter=blob --fail-on-flaky-tests
        env:
          APP_USERNAME: ${{ secrets.APP_USERNAME }}
          APP_PASSWORD: ${{ secrets.APP_PASSWORD }}
      - uses: actions/upload-artifact@v5
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report
          retention-days: 2

  report:
    needs: regression
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - uses: actions/download-artifact@v5
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true
      - run: npx playwright merge-reports --reporter html ./all-blob-reports
      - uses: actions/upload-artifact@v5
        with:
          name: html-report
          path: playwright-report
          retention-days: 14
```

| Part | Why it's there |
| --- | --- |
| `checks` job | Type errors and missing awaits fail in seconds, before any browser starts |
| `--grep @smoke` | Critical paths first; no point running 500 tests if login is broken |
| `--fail-on-flaky-tests` | A test that only passes on retry fails the job, so flakiness is fixed instead of ignored |
| `matrix` + `--shard` | Four machines each run a quarter of the suite |
| `--reporter=blob` + `merge-reports` | Shard results are combined into one HTML report |
| `secrets.*` | Credentials come from the repository's encrypted secrets, never from code |
| `if: ${{ !cancelled() }}` | Reports are uploaded even when tests fail, which is exactly when you need them |

Action versions above follow the current Playwright CI documentation as of November 2026; they change over time, so compare with the docs or with the workflow `npm init playwright` generates.

**Exercise D7**

Push your capstone (A15) to a GitHub repository with this pipeline. Expected: a pull request shows the jobs checks, smoke, four regression shards and report, and the report job's artifact contains one merged HTML report.

41

## The complete Playwright cheat sheet

Everything on one page, grouped by task. Every word in the code is clickable for the full explanation.

[CLI](#cs-cli)[Test structure](#cs-test)[Locators](#cs-loc)[Actions](#cs-act)[Assertions](#cs-assert)[Waiting](#cs-wait)[Page, context, browser](#cs-page)[Tabs, dialogs, files](#cs-events)[Network](#cs-net)[API](#cs-api)[Fixtures](#cs-fix)[Config](#cs-cfg)[Auth](#cs-auth)[CSS and XPath](#cs-sel)[TypeScript](#cs-ts)[MCP](#cs-mcp)

### Command line

| Goal | Command |
| --- | --- |
| New project | `npm init playwright@latest` |
| Install / update browsers | `npx playwright install` (`--with-deps` on Linux/CI) |
| Version | `npx playwright --version` |
| Run all | `npx playwright test` |
| One file / one line | `npx playwright test tests/login.spec.ts:12` |
| By title / tag / exclude tag | `-g "login"` · `--grep @smoke` · `--grep-invert @slow` |
| One browser | `--project=chromium` |
| See the browser | `--headed` |
| Visual runner | `--ui` |
| Step-by-step debugger | `--debug` |
| Parallelism / retries | `--workers=4` · `--retries=2` |
| Find flakiness | `--repeat-each=20` |
| Only last failures / changed files | `--last-failed` · `--only-changed` |
| List without running | `--list` |
| Split across machines | `--shard=1/4`, then `npx playwright merge-reports ./blob-reports` |
| Reporter | `--reporter=list` (also dot, line, failures, html, json, junit, github, blob) |
| Update screenshots | `--update-snapshots` |
| Traces for this run | `--trace on` |
| Report / trace | `npx playwright show-report` · `npx playwright show-trace trace.zip` |
| Record a test | `npx playwright codegen https://site` (`--device="iPhone 15"`, `--save-storage=auth.json`) |
| AI agents | `npx playwright init-agents --loop=claude` |

### Test structure

ts

```ts
import { test, expect } from '@playwright/test';

test.describe('Feature', () => {
  test.beforeAll(async () => { /* once per worker */ });
  test.beforeEach(async ({ page }) => { await page.goto('/'); });
  test.afterEach(async () => { /* after every test */ });

  test('does something', { tag: '@smoke' }, async ({ page }, testInfo) => {
    await test.step('first part', async () => { /* … */ });
  });

  test.skip('not ready', async () => {});
  test.fixme('known bug', async () => {});
  test('expected to fail', async () => { test.fail(); });
  test('slow one', async () => { test.slow(); });          // ×3 timeout
});

test.describe.configure({ mode: 'serial' });                // or 'parallel'
test.use({ viewport: { width: 375, height: 812 } });        // file / group override
```

### Locators

ts

```ts
page.getByRole('button', { name: 'Save' })          // 1st choice
page.getByRole('heading', { name: 'Title', level: 1, exact: true })
page.getByLabel('Email')
page.getByPlaceholder('Search')
page.getByText('Welcome')                           // substring, case-insensitive
page.getByText('Welcome', { exact: true })
page.getByText(/welcome/i)
page.getByAltText('logo')
page.getByTitle('Close')
page.getByTestId('cart')                            // data-testid (configurable)
page.locator('#id .class')                          // CSS
page.locator("//button[text()='Save']")             // XPath

loc.filter({ hasText: 'Jane' })                     // narrow
loc.filter({ hasNotText: 'Sold out' })
loc.filter({ has: page.getByRole('button') })
loc.filter({ visible: true })
loc.first(); loc.last(); loc.nth(2)                 // nth is 0-based
row.getByRole('button', { name: 'Edit' })           // chain = search inside
a.and(b); a.or(b)
page.frameLocator('iframe#pay').getByLabel('Card')  // iframe
page.locator('iframe').contentFrame()
await loc.count(); await loc.all()                  // count / array of locators
```

### Actions

ts

```ts
await page.goto('/path')
await page.goBack(); await page.goForward(); await page.reload()
await loc.click()                                   // { button: 'right' }, { modifiers: ['Shift'] }, { force: true }
await loc.dblclick()
await loc.fill('text')                              // clear + set
await loc.pressSequentially('abc', { delay: 100 })  // key by key
await loc.clear()
await loc.press('Enter')                            // 'Control+A', 'Tab', 'ArrowDown'
await loc.check(); await loc.uncheck(); await loc.setChecked(true)
await loc.selectOption('value'); await loc.selectOption({ label: 'Blue' }); await loc.selectOption(['a', 'b'])
await loc.hover()
await loc.focus(); await loc.blur()
await loc.setInputFiles('file.pdf')                 // [] to clear
await loc.dragTo(target)
await loc.scrollIntoViewIfNeeded()
await page.keyboard.press('Escape'); await page.keyboard.type('hi')
await page.mouse.click(100, 200); await page.mouse.wheel(0, 500)
const text = await loc.textContent()                // read once (no retry)
const value = await loc.inputValue()
const all = await loc.allTextContents()
```

### Assertions

| Web-first (retrying, `await` them) | Plain (once, no `await`) |
| --- | --- |
| `toBeVisible` · `toBeHidden` · `toBeAttached` · `toBeInViewport` `toBeEnabled` · `toBeDisabled` · `toBeEditable` · `toBeFocused` · `toBeChecked` · `toBeEmpty` `toHaveText` · `toContainText` · `toHaveValue` · `toHaveValues` `toHaveAttribute` · `toHaveClass` · `toHaveCSS` · `toHaveId` · `toHaveCount` `toHaveAccessibleName` · `toHaveRole` · `toMatchAriaSnapshot` page: `toHaveURL` · `toHaveTitle` · `toHaveScreenshot` API: `toBeOK` | `toBe` · `toEqual` · `toStrictEqual` `toContain` · `toHaveLength` · `toHaveProperty` · `toMatchObject` `toBeTruthy` · `toBeFalsy` · `toBeNull` · `toBeUndefined` · `toBeDefined` `toBeGreaterThan` · `toBeLessThan` · `toBeCloseTo` `toMatch` · `toThrow` |

ts

```ts
await expect(loc).toHaveText('Saved')
await expect(loc).not.toBeVisible()
await expect(loc).toBeVisible({ timeout: 10_000 })
await expect.soft(loc).toHaveText('x')               // continue after failure
await expect(loc, 'custom message').toBeVisible()
await expect.poll(async () => (await page.request.get('/status')).status()).toBe(200)
await expect(async () => { /* several expects */ }).toPass({ timeout: 10_000 })
await expect(page.getByRole('listitem')).toHaveText(['a', 'b', 'c'])   // whole list in order
```

### Waiting (only when an assertion won't do)

ts

```ts
// pattern: start the wait, trigger, then await
const urlP = page.waitForURL('**/dashboard'); await loginBtn.click(); await urlP
const resp = page.waitForResponse('**/api/save'); await save.click(); await resp
const req = page.waitForRequest(r => r.url().includes('/api/'))
await loc.waitFor({ state: 'hidden' })              // attached | detached | visible | hidden
await page.waitForLoadState('domcontentloaded')     // load | domcontentloaded | networkidle
await page.waitForFunction(() => document.fonts.status === 'loaded')
// avoid: await page.waitForTimeout(3000)
```

| Timeout | Default | Set |
| --- | --- | --- |
| Test | 30 s | `timeout`, `test.setTimeout()`, `test.slow()` |
| Expect | 5 s | `expect: { timeout }`, per call |
| Action / navigation | none | `use: { actionTimeout, navigationTimeout }`, per call |
| Global | none | `globalTimeout` |

### Page, context, browser

ts

```ts
page.url(); await page.title(); await page.content()
await page.setViewportSize({ width: 1280, height: 720 })
await page.screenshot({ path: 'shot.png', fullPage: true })
await page.evaluate(() => document.title)
page.on('console', m => console.log(m.type(), m.text()))
page.on('pageerror', e => console.log(e.message))
await page.clock.setFixedTime(new Date('2026-01-01T10:00:00'))

await context.addCookies([{ name: 'k', value: 'v', url: 'https://example.com' }])
await context.clearCookies()
await context.grantPermissions(['geolocation'])
await context.storageState({ path: 'state.json' })
const tab = await context.newPage(); context.pages()

const ctx2 = await browser.newContext({ storageState: 'admin.json' })
```

### Tabs, dialogs, uploads, downloads

ts

```ts
const popupP = page.waitForEvent('popup'); await link.click(); const popup = await popupP
page.once('dialog', d => d.accept())               // d.dismiss(), d.accept('prompt text'), d.message()
await input.setInputFiles({ name: 'a.txt', mimeType: 'text/plain', buffer: Buffer.from('hi') })
const fcP = page.waitForEvent('filechooser'); await uploadBtn.click(); (await fcP).setFiles('a.pdf')
const dlP = page.waitForEvent('download'); await exportBtn.click(); const dl = await dlP
await dl.saveAs('out/' + dl.suggestedFilename())
```

### Network

ts

```ts
await page.route('**/api/users', r => r.fulfill({ json: [{ id: 1 }] }))
await page.route('**/api/users', r => r.fulfill({ status: 500, body: 'boom' }))
await page.route('**/*.{png,jpg}', r => r.abort())
await page.route('**/api/**', r => r.continue({ headers: { ...r.request().headers(), 'x-test': '1' } }))
await page.route('**/api/item', async r => { const res = await r.fetch(); const json = await res.json(); json.name = 'X'; await r.fulfill({ response: res, json }) })
await page.unroute('**/api/users')
await context.route('**/analytics/**', r => r.abort())      // all pages
await page.routeFromHAR('hars/api.har', { url: '**/api/**', update: true })
await context.setOffline(true)
```

### API testing

ts

```ts
const res = await request.get('/posts/1', { params: { q: 'x' }, headers: { Authorization: 'Bearer t' } })
await request.post('/posts', { data: { title: 'x' } })      // JSON
await request.post('/login', { form: { user: 'a' } })       // url-encoded
await request.put('/posts/1', { data: {} }); await request.patch('/posts/1', { data: {} }); await request.delete('/posts/1')
res.status(); res.ok(); res.headers(); await res.json(); await res.text()
await expect(res).toBeOK()
```

### Fixtures

ts

```ts
import { test as base } from '@playwright/test';
export const test = base.extend<{ todo: string }, { dbUrl: string }>({
  todo: async ({ page }, use) => { /* setup */ await use('value'); /* teardown */ },
  dbUrl: [async ({}, use) => { await use('postgres://…'); }, { scope: 'worker' }],
});
// built-ins: page, context, browser, browserName, request, playwright
// options: { scope: 'worker' }, { auto: true }, { timeout: 60_000 }
```

### Config keys

| Top level | `use: { … }` |
| --- | --- |
| `testDir`, `testMatch`, `timeout`, `expect: { timeout }`, `fullyParallel`, `workers`, `retries`, `forbidOnly`, `reporter`, `projects`, `webServer`, `globalSetup`, `globalTeardown`, `outputDir`, `grep`, `globalTimeout` | `baseURL`, `headless`, `viewport`, `trace`, `screenshot`, `video`, `storageState`, `testIdAttribute`, `actionTimeout`, `navigationTimeout`, `locale`, `timezoneId`, `geolocation`, `permissions`, `colorScheme`, `httpCredentials`, `extraHTTPHeaders`, `ignoreHTTPSErrors`, `channel`, `...devices['Pixel 7']` |

### Authentication pattern

ts

```ts
// auth.setup.ts: log in, then
await page.context().storageState({ path: 'playwright/.auth/user.json' })
// config projects:
// { name: 'setup', testMatch: /.*\.setup\.ts/ },
// { name: 'chromium', use: { storageState: 'playwright/.auth/user.json' }, dependencies: ['setup'] }
test.use({ storageState: { cookies: [], origins: [] } })    // a logged-out test
```

### CSS and XPath quick reference

| Need | CSS | XPath |
| --- | --- | --- |
| By id | `#user` | `//*[@id='user']` |
| By class | `.btn` | `//*[contains(@class,'btn')]` |
| By attribute | `input[name="q"]` | `//input[@name='q']` |
| Starts with / contains | `[id^="row-"]` · `[id*="row"]` | `//*[starts-with(@id,'row-')]` · `//*[contains(@id,'row')]` |
| Descendant / child | `form input` · `form > input` | `//form//input` · `//form/input` |
| By text | (not in CSS; use `getByText`) | `//a[text()='Home']` · `//a[contains(text(),'Ho')]` |
| Nth | `li:nth-child(2)` | `(//li)[2]` |
| Parent | (use `:has()`: `div:has(> input)`) | `//input/..` |
| Shadow DOM | pierces open shadow roots in Playwright | does not pierce |

### TypeScript in tests

ts

```ts
const [a, b] = await Promise.all([request.get('/a'), request.get('/b')])
for (const item of items) { await item.click() }            // NOT items.forEach(async …)
const prices = texts.map(t => Number(t.replace('$', '')))
const { name, ...rest } = user; const copy = { ...user, role: 'admin' }
const city = user.address?.city ?? 'unknown'
interface User { name: string; role: 'admin' | 'buyer' }
const id = `order-${Date.now()}`
```

### Playwright MCP

json · claude_desktop_config.json

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--caps=testing,storage", "--isolated"]
    }
  }
}
```

| Option | Effect | Option | Effect |
| --- | --- | --- | --- |
| `--headless` | no window | `--browser=firefox` | chrome (default), firefox, webkit, msedge |
| `--isolated` | in-memory profile | `--storage-state=auth.json` | start logged in |
| `--caps=…` | testing, network, storage, devtools, vision, pdf, config | `--device="iPhone 15"` | emulation |
| `--secrets ./.secrets` | hide values from the model | `--port 8931` | HTTP server mode |
| `--allowed-origins` | limit sites (convenience guard) | `--codegen=typescript` | code shown per action |

Core tools: `browser_navigate`, `browser_snapshot`, `browser_find`, `browser_click`, `browser_type`, `browser_fill_form`, `browser_select_option`, `browser_press_key`, `browser_hover`, `browser_drag`, `browser_file_upload`, `browser_handle_dialog`, `browser_wait_for`, `browser_take_screenshot`, `browser_evaluate`, `browser_run_code_unsafe`, `browser_console_messages`, `browser_network_requests`, `browser_tabs`, `browser_resize`, `browser_close`. Elements are targeted by snapshot refs such as `e15`.

42

## Error decoder: message → cause → fix

Search for the error you see and get the usual cause and fix.

| Message contains | Usual cause | Fix |
| --- | --- | --- |
| `strict mode violation: … resolved to N elements` | The locator matches several elements and an action needs exactly one. | Make it specific: role + name, `exact: true`, `filter()`, scope to a parent. Use `.first()` only when the first is genuinely what you want. |
| `Test timeout of 30000ms exceeded` | The whole test took too long, usually stuck waiting for an element that never became actionable. | Read the call log: element not found (wrong locator, wrong page, inside an iframe), covered, disabled, or animating. Fix that; raise the timeout only for genuinely long tests. |
| `expect(locator).toHaveText(expected) failed` … `Timeout: 5000ms` | The text never matched within the expect timeout. | Compare Expected vs Received. Extra text: use `toContainText` or a regex. Wrong element: fix the locator. Slow: raise that assertion's timeout. |
| call log says `element is not visible` | Element exists but is hidden (another tab panel, collapsed menu, `display:none`). | Open the menu/tab first; check you're targeting the visible copy (mobile vs desktop markup). |
| call log says `… intercepts pointer events` | Another element (overlay, cookie banner, modal) covers the target. | Close or wait for the overlay to disappear. Don't use `force: true` to skip a real UI problem. |
| call log says `element is not stable` | The element is animating or moving. | Usually resolves by itself; if not, wait for the animation's end state or disable animations in test. |
| call log says `element is not enabled` | Button disabled until the form is valid. | Fill required fields first; assert `toBeEnabled()` to document the rule. |
| `element is inert` (1.65+) | Target is behind an open modal or drawer (inside an `inert` region). | Close the modal or interact with the modal's own controls. |
| `Cannot type text into input[type=number]` | `fill()` with non-numeric text on a number input. | Use numeric strings, or `pressSequentially()` to test rejection. |
| `Target page, context or browser has been closed` | The test continued after the page closed, often a missing `await` so code ran after the test ended. | Add the missing `await`; don't close shared pages; check popups you closed. |
| `Executable doesn't exist at …` | Browsers not installed for this Playwright version. | `npx playwright install` (and use the matching Docker image tag). |
| `No tests found` | File name doesn't match `.spec.ts`/`.test.ts`, wrong `testDir`, or a filter matched nothing. | Check the name and path; run `npx playwright test --list`. |
| `Cannot find module …` | Wrong import path or missing package. | Fix the relative path; `npm install` the package. |
| `Cannot read properties of undefined (reading 'getByRole')` in a page object (1.65+) | A class field uses `this.page` before the constructor sets it. | Create locators inside the constructor. |
| `Ref e12 not found in the current page snapshot` (MCP) | The page changed after the snapshot; refs are stale. | Take a new snapshot (most tools return one automatically). |
| `toHaveScreenshot` failure with `N pixels (ratio … of all image pixels) are different.` | Visual change, or baseline from another OS or browser version. | Open the diff in the report; if intended, `--update-snapshots`; generate CI baselines on CI's OS. |
| `net::ERR_NAME_NOT_RESOLVED` / `ERR_CONNECTION_REFUSED` | Wrong URL/baseURL or the app isn't running. | Check `baseURL`; use `webServer` in config to start local apps. |
| Test passes alone, fails in the full run | Shared data or order dependence between tests. | Unique data per test; no reliance on earlier tests; avoid serial mode. |

Exact wording can vary slightly between versions; search for the distinctive part of the message.

43

## How Playwright interviews really run, and a mock interview

Goal: practice the way you'll be tested: one question at a time, against the clock, out loud, then compare with a model answer.

### The usual rounds

| Round | What happens | What they look for |
| --- | --- | --- |
| 1. Screening | "Tell me about yourself", your project, your framework, why Playwright | Clear, honest story; real ownership; numbers (suite size, run time) |
| 2. Concepts | Rapid questions: locators, waits, fixtures, POM, config, CI | Precise vocabulary and the "why" behind each choice |
| 3. Live coding | Automate a flow on a site in 15–30 minutes, often sharing your screen | Good locators, web-first assertions, no sleeps, talking while coding |
| 4. Debugging / code review | "Why does this test fail?" or "Review this test" | Reading errors, spotting anti-patterns fast, fixing the cause |
| 5. Scenario and design | "How would you test X?", "Design a framework for Y", "CI is flaky" | Structured thinking, trade-offs, risk-based choices |
| 6. AI and MCP (role-dependent) | MCP, agents, AI-generated tests, risks. Common in teams adopting AI tooling; many interviews skip it. | Practical, critical use of AI, not hype |
| 7. Behavioral | Conflicts, mistakes, deadlines, influencing developers | STAR stories with a result and a lesson |

### How to answer like a pro

- **Definition → why → example → trade-off.** "A fixture is… We use it because… In my suite… The downside is…"
- **Think aloud in live coding.** Say which locator you choose and why before typing.
- **Be honest.** "I haven't used sharding in production, but here's how it works and how I'd set it up" beats a guess.
- **Use numbers** when you have them: "180 tests, 12 minutes on 4 shards, flaky rate under 1%".

### How interviewers score you

Most structured interviews rate each area on a scale. Use this 1–5 rubric to judge your own answers in the simulator and in the live-coding round.

| Dimension | 1–2 | 3 | 4–5 |
| --- | --- | --- | --- |
| Technical correctness | Wrong or vague | Correct, little depth | Correct, precise terms, knows the why and the limits |
| Locator strategy | Positional CSS/XPath | Mixed | Role/label/test-id first; justifies exceptions |
| Async and waiting | Sleeps, missing awaits | Mostly right | Web-first assertions; listens before triggering events |
| Code quality | Duplication, magic values | Readable | Clear names, page objects/fixtures, no hidden coupling |
| Debugging method | Guesses | Reads the error | Error → trace → reproduce → root cause → fix |
| Design decisions | No reasoning | Some reasons | Options compared, trade-offs stated |
| Maintainability | Brittle | Acceptable | Isolated tests, unique data, easy to change |
| Communication | Silent or rambling | Understandable | Structured, thinks aloud, asks clarifying questions |

### Mock interview simulator

Pick a format. Each question has a time budget. Answer **out loud** (or type notes), then reveal the model answer and tick the key points you actually covered. Your score is the share of key points covered, per round. It is a self-assessed practice indicator, not a prediction of any real interview result.

Interview format

### Past interviews

| Date | Format | Score | Weakest round |
| --- | --- | --- | --- |

44

## Round 2: concept question bank

Goal: answer any Playwright or Playwright MCP question clearly. Say the answer out loud before opening it.

45

## Round 3: live coding tasks

Goal: solve realistic interview tasks within the time limit. Start a timer, don't open the solution until time is up, then score yourself with the rubric.

All facts in the "Expected" boxes were checked on the live sites on 11 November 2026.

L1

### Hidden element revealed after loading

10 minutes · the-internet.herokuapp.com/dynamic_loading/1

**Interviewer says:** "The text is already in the page but hidden. Prove that it's hidden first, click Start, then prove it becomes visible and the loader goes away. No sleeps."

**Expected**

Before Start, `#finish` exists but is hidden and contains "Hello World!". After Start, it is visible and `#loading` is hidden.

Rubric (what the interviewer checks)

- Uses `toBeHidden()` before and `toBeVisible()` after, not `isVisible()` + `expect(true)`
- Raises the timeout on the one slow assertion only
- Explains the difference between attached and visible

Show solution

tests/interview/l1.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('hidden element becomes visible', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/dynamic_loading/1');
  const finish = page.locator('#finish');
  await expect(finish).toBeAttached();
  await expect(finish).toBeHidden();
  await page.getByRole('button', { name: 'Start' }).click();
  await expect(finish).toBeVisible({ timeout: 10_000 });
  await expect(finish).toHaveText('Hello World!');
  await expect(page.locator('#loading')).toBeHidden();
});
```

L2

### Add and remove elements

15 minutes · the-internet.herokuapp.com/add_remove_elements/

**Interviewer says:** "Click 'Add Element' three times, check there are three Delete buttons, delete one, check two remain. Then tell me what happens if you click `getByRole('button', { name: 'Delete' })` directly."

**Expected**

3 Delete buttons, then 2. Clicking the bare locator with 3 matches fails with: `strict mode violation: getByRole('button', { name: 'Delete' }) resolved to 3 elements` (real message from the live page).

Rubric

- Uses `toHaveCount` (retrying), not `count()` + compare
- Explains strict mode and why Playwright refuses to guess
- Picks an element deliberately (`.first()` is fine here because all buttons are identical) and says so

Show solution

tests/interview/l2.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('add and remove elements', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/add_remove_elements/');
  const add = page.getByRole('button', { name: 'Add Element' });
  const deletes = page.getByRole('button', { name: 'Delete' });
  for (let i = 0; i < 3; i++) await add.click();
  await expect(deletes).toHaveCount(3);
  await deletes.first().click();          // identical buttons, so position is fine here
  await expect(deletes).toHaveCount(2);
});
```

L3

### Find a value by logic, not by position

15 minutes · the-internet.herokuapp.com/tables

**Interviewer says:** "In the first table, find the email of the person who owes the most, without hard-coding which row it is."

**Expected**

Highest Due is $100.00 (Jason Doe), email **jdoe@hotmail.com**.

Rubric

- Reads rows, converts "$100.00" to a number, finds the max in code
- Waits for the table (count assertion) before reading values once
- Mentions that if the UI can sort, sorting is another valid approach

Show solution

tests/interview/l3.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('email of the biggest debtor', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/tables');
  const rows = page.locator('#table1 tbody tr');
  await expect(rows).toHaveCount(4);

  let best = { due: -1, email: '' };
  for (const row of await rows.all()) {
    const cells = await row.locator('td').allTextContents();      // Last, First, Email, Due, Web, Action
    const due = Number(cells[3].replace('$', ''));
    if (due > best.due) best = { due, email: cells[2] };
  }
  expect(best).toEqual({ due: 100, email: 'jdoe@hotmail.com' });
});
```

L4

### Edit and delete a todo with a page object

20 minutes · demo.playwright.dev/todomvc

**Interviewer says:** "Write a small TodoPage class with add, edit and remove, then a test: add 'Buy milk', rename it to 'Buy oat milk' by double-clicking, then delete it."

**Expected**

Double-clicking the title shows a textbox named **Edit**. After Enter, the title is "Buy oat milk". Hovering the item reveals a button named **Delete**; after clicking it, 0 items remain.

Rubric

- Locators created in the constructor; methods named by intent
- Scopes edit/delete inside the right item (filter by text)
- Explains why hover is needed before the delete button is clickable

Show solution

tests/interview/l4.spec.ts

```ts
import { test, expect, type Page, type Locator } from '@playwright/test';

class TodoPage {
  readonly page: Page;
  readonly newTodo: Locator;
  readonly items: Locator;
  constructor(page: Page) {
    this.page = page;
    this.newTodo = page.getByPlaceholder('What needs to be done?');
    this.items = page.getByTestId('todo-item');
  }
  async goto() { await this.page.goto('https://demo.playwright.dev/todomvc'); }
  item(text: string) { return this.items.filter({ hasText: text }); }
  async add(text: string) { await this.newTodo.fill(text); await this.newTodo.press('Enter'); }
  async rename(from: string, to: string) {
    await this.item(from).getByTestId('todo-title').dblclick();
    const editor = this.item(from).getByRole('textbox', { name: 'Edit' });
    await editor.fill(to);
    await editor.press('Enter');
  }
  async remove(text: string) {
    const item = this.item(text);
    await item.hover();
    await item.getByRole('button', { name: 'Delete' }).click();
  }
}

test('edit and delete a todo', async ({ page }) => {
  const todos = new TodoPage(page);
  await todos.goto();
  await todos.add('Buy milk');
  await todos.rename('Buy milk', 'Buy oat milk');
  await expect(todos.items).toHaveText(['Buy oat milk']);
  await todos.remove('Buy oat milk');
  await expect(todos.items).toHaveCount(0);
});
```

L5

### Cheapest two items in the cart

25 minutes · saucedemo.com (demo users are shown on its login page)

**Interviewer says:** "Log in, add the two cheapest products to the cart without hard-coding their names, then verify the cart badge and that both are in the cart."

**Expected**

Cheapest: **Sauce Labs Onesie** ($7.99) and **Sauce Labs Bike Light** ($9.99). Badge shows **2**.

Rubric

- Reads names and prices, sorts in code (or uses the sort dropdown and explains it)
- Clicks "Add to cart" inside the right product card, not by global index
- Credentials come from variables/env, not scattered literals

Show solution

tests/interview/l5.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('two cheapest products into the cart', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/');
  await page.getByPlaceholder('Username').fill(process.env.SAUCE_USER ?? 'standard_user');
  await page.getByPlaceholder('Password').fill(process.env.SAUCE_PASS ?? 'secret_sauce');
  await page.getByRole('button', { name: 'Login' }).click();

  const cards = page.locator('[data-test="inventory-item"]');
  await expect(cards).toHaveCount(6);
  const products: { name: string; price: number }[] = [];
  for (const card of await cards.all()) {
    const name = (await card.locator('[data-test="inventory-item-name"]').textContent()) ?? '';
    const price = Number(((await card.locator('[data-test="inventory-item-price"]').textContent()) ?? '').replace('$', ''));
    products.push({ name, price });
  }
  const cheapest = [...products].sort((a, b) => a.price - b.price).slice(0, 2);
  expect(cheapest.map(p => p.name)).toEqual(['Sauce Labs Onesie', 'Sauce Labs Bike Light']);

  for (const p of cheapest) {
    await cards.filter({ hasText: p.name }).getByRole('button', { name: 'Add to cart' }).click();
  }
  await expect(page.locator('[data-test="shopping-cart-badge"]')).toHaveText('2');
  await page.locator('[data-test="shopping-cart-link"]').click();
  for (const p of cheapest) await expect(page.getByText(p.name)).toBeVisible();
});
```

Not run by me (it logs in). Product names and prices were read from the live inventory page.

L6

### API + mocked UI in one test

20 minutes · jsonplaceholder.typicode.com

**Interviewer says:** "Fetch user 1 through the API. Then make the browser show a fake users list containing only that user's name with 'Mocked' in front, and verify the page shows it."

**Expected**

User 1 is **Leanne Graham**. The page shows "Mocked Leanne Graham" and not "Ervin Howell" (user 2).

Rubric

- Uses the `request` fixture for the API part
- Registers `page.route` before `goto`
- Asserts absence with `toHaveCount(0)`

Show solution

tests/interview/l6.spec.ts

```ts
import { test, expect } from '@playwright/test';

test('API data drives a mocked page', async ({ page, request }) => {
  const res = await request.get('https://jsonplaceholder.typicode.com/users/1');
  await expect(res).toBeOK();
  const user = await res.json();
  expect(user.name).toBe('Leanne Graham');

  await page.route('**/users', route => route.fulfill({ json: [{ id: 1, name: `Mocked ${user.name}` }] }));
  await page.goto('https://jsonplaceholder.typicode.com/users');
  await expect(page.getByText('Mocked Leanne Graham')).toBeVisible();
  await expect(page.getByText('Ervin Howell')).toHaveCount(0);
});
```

46

## Round 4: debugging and code review

Goal: find the bug from the code and the error, then explain the fix. Interviewers love this round because it shows real experience.

B1

### "The test passes, but the bug is still there"

Missing await

buggy test

```ts
test('shows success after login', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/login');
  await page.getByLabel('Username').fill('tomsmith');
  await page.getByLabel('Password').fill('wrong');
  await page.getByRole('button', { name: 'Login' }).click();
  expect(page.locator('#flash')).toContainText('You logged into a secure area!');
});
```

Show answer

The assertion has no `await`. It returns a Promise that nobody waits for, so the test can finish before the check completes. The result is unreliable: it may pass while the bug exists, or fail later with a confusing error such as "Target page, context or browser has been closed". Add `await`. Prevent it permanently with the ESLint rule `@typescript-eslint/no-floating-promises`.

B2

### Strict mode violation

Locator matches several elements

error output

```bash
Error: locator.click: Error: strict mode violation: getByRole('button', { name: 'Delete' }) resolved to 3 elements:
    1) <button class="added-manually" onclick="deleteElement()">Delete</button> aka getByRole('button', { name: 'Delete' }).first()
    …
```

Show answer

Three identical Delete buttons exist. Playwright won't guess which to click. Decide which one the test means: scope by a parent or by text (`row.filter({ hasText })`), or, when they are truly identical, choose by position on purpose (`.first()`) and say why. Note the error even suggests a locator for each match.

B3

### "Works on my machine, fails on CI"

One-time read

buggy test

```ts
test('loads the greeting', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/dynamic_loading/2');
  await page.getByRole('button', { name: 'Start' }).click();
  await page.waitForTimeout(5000);
  expect(await page.locator('#finish').textContent()).toBe('Hello World!');
});
```

Show answer

Two problems. The fixed 5-second sleep is just enough on a fast laptop and too short on a slow CI machine (the page itself waits 5 s). And `textContent()` reads once: if `#finish` isn't there yet, it fails immediately. Replace both lines with `await expect(page.getByRole('heading', { name: 'Hello World!' })).toBeVisible({ timeout: 10_000 })`, which waits only as long as needed.

B4

### "I accept the confirm, but the page says Cancel"

Handler registered too late

buggy test

```ts
test('accept confirm', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/javascript_alerts');
  await page.getByRole('button', { name: 'Click for JS Confirm' }).click();
  page.once('dialog', d => d.accept());
  await expect(page.locator('#result')).toHaveText('You clicked: Ok');   // fails: "You clicked: Cancel"
});
```

Show answer

The dialog opens during the click. With no handler registered yet, Playwright dismisses it automatically, so the page records Cancel. Register `page.once('dialog', …)` **before** the click.

B5

### Popup never arrives

Waiting for an event after it fired

buggy test

```ts
test('new window', async ({ page }) => {
  await page.goto('https://the-internet.herokuapp.com/windows');
  await page.getByRole('link', { name: 'Click Here' }).click();
  const popup = await page.waitForEvent('popup');      // may hang until the test times out
  await expect(popup.getByRole('heading', { name: 'New Window' })).toBeVisible();
});
```

Show answer

The popup can open before `waitForEvent` starts listening, so it is missed and the wait times out. Create the promise first: `const p = page.waitForEvent('popup'); await click; const popup = await p;`. Same rule for downloads, responses and file choosers.

B6

### Page object crashes after upgrading to 1.65

Class fields

buggy page object

```ts
class LoginPage {
  readonly submit = this.page.getByRole('button', { name: 'Login' });
  constructor(private readonly page: Page) {}
}
// TypeError: Cannot read properties of undefined (reading 'getByRole')
```

Show answer

Since 1.65, TypeScript class fields are compiled per `useDefineForClassFields`: field initializers run before the constructor's parameter property assigns `page`. Move the locator into the constructor (`this.submit = page.getByRole(…)`), or set `useDefineForClassFields: false` in tsconfig. `npx tsc --noEmit` reports these as error TS2729.

B7

### CI fails before any test runs

Leftover test.only

error output on CI

```bash
Error: item focused with '.only' is not allowed due to the 'forbidOnly' option in playwright.config.ts: "…test title…"
```

Show answer

Someone committed `test.only`. The config's `forbidOnly: !!process.env.CI` correctly blocks the run so the rest of the suite isn't silently skipped. Remove the `.only`.

### Code review: find every problem

review this test

```ts
let orderId: string;                                         // 1

test('create order', async ({ page }) => {
  await page.goto('https://shop.example.com/login');
  await page.locator('/html/body/div[2]/form/input[1]').fill('admin');          // 2
  await page.locator('/html/body/div[2]/form/input[2]').fill('Adm1n!2024');     // 3
  await page.click('text=Login');
  await page.waitForTimeout(3000);                                              // 4
  await page.locator('.btn').nth(4).click();                                    // 5
  orderId = (await page.locator('#order-id').textContent())!;
});

test('check order', async ({ page }) => {
  await page.goto(`https://shop.example.com/orders/${orderId}`);                // 6
  try {
    expect(await page.locator('.status').textContent()).toBe('Paid');           // 7
  } catch (e) {
    console.log('status check failed');                                         // 8
  }
});
```

Show the review

1. **Shared mutable state between tests** (`orderId`): breaks in parallel runs and when run alone. Create the order in the test that needs it, or through an API fixture.
2. **Absolute XPath**: breaks on any layout change. Use `getByLabel('Username')`.
3. **Hard-coded password in code**: use environment variables or a storage-state login.
4. **Fixed sleep**: slow and still flaky. Wait for a real signal (URL, heading).
5. **Index-based CSS** (`.btn` 5th): meaningless and fragile. Use role + name.
6. **Order dependence**: test 2 needs test 1's result; fails if run alone, in another worker, or after a test-1 failure.
7. **One-time read** instead of a web-first assertion: `await expect(status).toHaveText('Paid')`.
8. **Swallowed failure**: the try/catch makes a failing check pass. Never catch assertion errors to hide them.

Also: the first test has **no assertion** that the order was created, and `page.click('text=Login')` is the older page-level action style; prefer `page.getByRole('button', { name: 'Login' }).click()`.

47

## Round 5: scenarios, framework design and behavioral

Goal: structured answers to open questions. Use a shape: clarify → options → recommendation → trade-offs.

### Behavioral questions (use STAR)

**S**ituation (one sentence) → **T**ask (your responsibility) → **A**ction (what *you* did, the longest part) → **R**esult (a number or outcome) + what you learned. Prepare 4–5 true stories you can adapt.

### Questions to ask the interviewer

- How big is the current suite, how long does it take, and how often is it red for reasons other than real bugs?
- Who writes and maintains tests: QA only, or developers too?
- What runs on each pull request, and what runs nightly?
- How do you handle test data and environments?
- Are you using or evaluating AI-assisted testing (MCP, test agents)?
- What would success look like for this role after six months?

48

## Placement guide for students and freshers

Goal: turn this course into a placement-ready profile: the right skills, a project to show, an honest resume, and practice for each hiring round.

### What fresher QA / SDET hiring usually checks

| Round (common pattern) | What it tests | Where to prepare in this course |
| --- | --- | --- |
| Online aptitude test | Quantitative, logical reasoning, English | Outside this course: practise regularly on aptitude practice sites |
| Coding test | Basic programs, arrays, strings, logic | "Coding round practice" below, lesson D1 |
| Technical interview 1 | Testing fundamentals, test cases, bug reports | Software testing fundamentals lesson |
| Technical interview 2 | Automation: Playwright, locators, waits, framework, live coding | Parts A, C, D, F (rounds 2–4) |
| Project discussion | Explain what you built and why | Part G challenge + "decisions" note |
| HR | Communication, attitude, fit | Behavioral questions in Round 5 |

Rounds differ between companies; read each job description and practise the rounds it mentions.

### A 16-week plan for final-year students (about 1 hour a day)

Weeks 1–2**Foundations**Setup from zero, programming basics, testing fundamentals.

Weeks 3–8**Playwright**Parts A and C on the 12-week plan in lesson 0, at a slower pace. Do every assignment without opening solutions first.

Weeks 9–11**Professional track**Part D. Push your capstone to GitHub with CI.

Weeks 12–14**Portfolio project**Part G challenge. Write the README and decisions note.

Weeks 15–16**Interview practice**Coding practice below, Part F rounds, the Fresher mock interview until you reach 80%+.

Part B (AI and MCP) is optional for placements; it helps for roles that mention AI-assisted testing.

### Your resume: honest and specific

Recruiters look for proof. Only list what you can explain in detail; interviewers will ask about every line.

example project section (fill in your real numbers and links)

```bash
PROJECT: E2E test automation suite for [application name]          github.com/[you]/[repo]
- Built [N] Playwright + TypeScript tests covering login, forms, cart and checkout,
  running on Chromium, Firefox and WebKit.
- Designed the framework with page objects, custom fixtures and API-based test data.
- Set up GitHub Actions with type-checking, linting, smoke tests and sharded regression
  ([N] min total run time); HTML reports published on every run.
- Applied equivalence partitioning and boundary values to choose [N] negative test cases.
SKILLS: Playwright, TypeScript, API testing, Git, GitHub Actions, test design, bug reporting
```

- Put the GitHub link where it's easy to click. Pin the repository on your GitHub profile.
- Make sure the README lets a stranger run your tests in five minutes.
- Don't list tools you've only read about.

### Coding round practice

Fresher coding rounds often ask short programs like these. Solve each yourself first, then compare. Put solutions in `tests/coding.spec.ts` and run `npx playwright test coding --project=chromium --reporter=list`: the checks run without opening a browser.

| # | Problem | Example |
| --- | --- | --- |
| 1 | Reverse a string | `"playwright"` → `"thgirwyalp"` |
| 2 | Is it a palindrome? (ignore case, spaces and punctuation) | `"Madam"` → true |
| 3 | Count how often each character appears | `"test"` → t:2, e:1, s:1 |
| 4 | Find duplicate numbers in an array | `[1,2,3,2,4,1]` → `[2,1]` |
| 5 | First n Fibonacci numbers | n=7 → `[0,1,1,2,3,5,8]` |
| 6 | Second largest distinct number | `[10,5,10,8]` → 8 |
| 7 | FizzBuzz for 1..15 | 3 → "Fizz", 5 → "Buzz", 15 → "FizzBuzz" |
| 8 | Count vowels | `"Automation"` → 6 |

Show solutions with tests

tests/coding.spec.ts

```ts
import { test, expect } from '@playwright/test';

const reverse = (s: string): string => s.split('').reverse().join('');

const isPalindrome = (s: string): boolean => {
  const clean = s.toLowerCase().replace(/[^a-z0-9]/g, '');
  return clean === reverse(clean);
};

const charCount = (s: string): Record<string, number> => {
  const counts: Record<string, number> = {};
  for (const ch of s) counts[ch] = (counts[ch] ?? 0) + 1;
  return counts;
};

const duplicates = (nums: number[]): number[] => {
  const seen = new Set<number>();
  const dups = new Set<number>();
  for (const n of nums) {
    if (seen.has(n)) dups.add(n);
    seen.add(n);
  }
  return [...dups];                       // in the order each duplicate was found
};

const fibonacci = (n: number): number[] => {
  const out: number[] = [];
  let a = 0, b = 1;
  for (let i = 0; i < n; i++) { out.push(a); [a, b] = [b, a + b]; }
  return out;
};

const secondLargest = (nums: number[]): number | undefined => {
  const unique = [...new Set(nums)].sort((x, y) => y - x);
  return unique[1];                       // undefined if there is no second distinct value
};

const fizzBuzz = (n: number): string[] => {
  const out: string[] = [];
  for (let i = 1; i <= n; i++) {
    if (i % 15 === 0) out.push('FizzBuzz');
    else if (i % 3 === 0) out.push('Fizz');
    else if (i % 5 === 0) out.push('Buzz');
    else out.push(String(i));
  }
  return out;
};

const countVowels = (s: string): number => (s.toLowerCase().match(/[aeiou]/g) ?? []).length;

test('coding round practice', () => {
  expect(reverse('playwright')).toBe('thgirwyalp');
  expect(isPalindrome('Madam')).toBe(true);
  expect(isPalindrome('A man, a plan, a canal: Panama')).toBe(true);
  expect(isPalindrome('Playwright')).toBe(false);
  expect(charCount('test')).toEqual({ t: 2, e: 1, s: 1 });
  expect(duplicates([1, 2, 3, 2, 4, 1])).toEqual([2, 1]);
  expect(fibonacci(7)).toEqual([0, 1, 1, 2, 3, 5, 8]);
  expect(secondLargest([10, 5, 10, 8])).toBe(8);
  expect(secondLargest([4, 4])).toBeUndefined();
  expect(fizzBuzz(15).slice(-3)).toEqual(['13', '14', 'FizzBuzz']);
  expect(fizzBuzz(5)).toEqual(['1', '2', 'Fizz', '4', 'Buzz']);
  expect(countVowels('Automation')).toBe(6);
});
```

In an interview, also say the time cost: most of these look at each item once (linear time). Using a `Set` for duplicates avoids comparing every pair.

### Fresher questions with model answers

These are also in the **Fresher / campus** format of the mock interview simulator (lesson F1).

49

## The independent automation engineer challenge

Goal: prove you can do the job alone, on an application you haven't automated before, with no solutions to look at. The result is a portfolio project you can show in interviews.

**Rules**

No solutions are provided for this part, on purpose. You may use the official docs, this course's lessons and cheat sheet. If you use AI tools (MCP, agents), say where in your README and review everything they generate.

### Choose your application

Pick an application you have **not** automated in this course, that allows automated testing, and that has at least a login or form, a list, and a multi-step flow. Options:

- Pages of `the-internet.herokuapp.com` the course didn't use (Form Validation, Sortable Data Tables, Notification Messages, Floating Menu, Entry Ad, Context Menu, Large & Deep DOM…), combined into one suite.
- Another public practice application intended for test automation. Check its terms first.
- An open-source web app you run locally (it starts with `webServer` in your config).

### The ten challenges

| # | Challenge | Required outcome |
| --- | --- | --- |
| 1 | Application analysis | A list of the app's main workflows and what can break in each |
| 2 | Test design | A risk-based test plan (Part D2): priorities, EP/BVA cases, what you will not automate and why |
| 3 | Framework | Folder structure, config, fixtures, page objects, env validation (Part D3) |
| 4 | UI automation | Login (logged-out tests), a form with validation, a list/table, one end-to-end journey |
| 5 | API automation | At least one API used for setup or verification, with cleanup in a fixture (if the app has no API, document how you would add one) |
| 6 | Network testing | One mocked response and one simulated failure, with the UI's reaction asserted |
| 7 | Cross-browser | Chromium, Firefox and WebKit projects; note any real differences |
| 8 | CI/CD | The Part D7 pipeline: type-check, lint, smoke, sharded regression, merged report, fail on flaky |
| 9 | Debugging | Break three tests on purpose (locator, timing, data). For each, write the error, how you found the cause, and the fix |
| 10 | Code review | Review your own oldest test as if it were a colleague's, then improve it in a separate commit |

### Deliverables

[ ] A public GitHub repository [ ] README: what the suite covers, how to install and run it, environment variables needed [ ] Test strategy document (challenges 1–2) [ ] The framework and tests (challenges 3–7) [ ] A working CI workflow with a green run [ ] The merged HTML report from CI (as an artifact or screenshots) [ ] Debugging notes (challenge 9) and the review commit (challenge 10) [ ] A one-page "decisions" note: locator strategy, auth strategy, data strategy, what you would do next

### Self-assessment rubric

Score each area 1–5. Be strict: 5 means a senior reviewer would approve it without changes.

| Area | 1–2 (needs work) | 3 (acceptable) | 4–5 (professional) |
| --- | --- | --- | --- |
| Test design | Tests chosen ad hoc | Main flows covered | Risk-based, EP/BVA applied, exclusions justified |
| Locators | CSS/XPath by position | Mostly stable | Role/label/test-id first; every exception explained |
| Assertions and waiting | Sleeps or one-time reads | Web-first mostly | Web-first everywhere; events awaited correctly |
| Structure | Copy-paste between tests | Some page objects | Fixtures + page objects + builders; tests read like stories |
| Isolation and data | Order-dependent | Mostly independent | Unique data, cleanup, passes with `--repeat-each=5` in parallel |
| CI and reporting | Runs locally only | Runs in CI | Checks, smoke, shards, merged report, flaky-fail, secrets |
| Debugging | Guesses | Reads errors | Uses traces, explains root causes clearly |
| Communication | No README | Basic README | Clear README and decisions note a new teammate can follow |

A completed challenge with mostly 4s is strong evidence for junior-to-mid automation roles. It is not a guarantee of any interview outcome; it is something concrete to show and discuss.

50

## Verification log

What was checked, how, and what was not. Read this before trusting any example blindly.

| Check | How | Date | Result |
| --- | --- | --- | --- |
| All 106+ TypeScript examples | Compiled with `tsc --strict` against `@playwright/test` 1.65.0 type definitions | 11 Nov 2026 | Pass, except debugging case B6, which is intentionally broken and fails with TS2729 as described |
| Error messages quoted in the course | Searched in the Playwright 1.65.0 package source, or captured from real runs | 11 Nov 2026 | Matched |
| Assignments A2–A7, A11, A12 (part 1) | Executed with Playwright in Google Chrome on a Windows PC through Playwright MCP, using the same locators and checks as the solutions | 11 Nov 2026 | Pass |
| Part D examples (D1, D2, D4 except Basic Auth), live coding L1–L4 and L6, lesson examples for checkboxes, dropdowns, keyboard, dialogs and network mocking | Same as above | 11 Nov 2026 | Pass |
| Setup lesson (files created, "6 tests in 1 file") | Created a fresh project with `npm init playwright@latest` and listed its tests | 11 Nov 2026 | Matched |
| Programming basics (S2) and coding-round solutions (F6) | Run with the Playwright 1.65 test runner (no browser needed) | 11 Nov 2026 | 4 passed |
| Practice-site facts (messages, prices, totals, names, attributes) | Read from the live pages | 11 Nov 2026 | Recorded in the "Expected" boxes |
| ESLint configuration (Part D3) | Ran ESLint 10.14 + typescript-eslint 8.72 on a file with two missing awaits | 11 Nov 2026 | Both reported |
| Page scripts (navigation, quizzes, exams, simulator, glossary, playground) | Run in a simulated browser (jsdom) with automated clicks | 11 Nov 2026 | No script errors |
| **Not run**: A1, A8, A9, A10, A12 part 2, A13, A14, L5, D4 Basic Auth | These sign in to a site; the course author did not type passwords into websites. Their expected facts were read from the live pages. | n/a | Run them yourself: `npx playwright test assignments --project=chromium --reporter=list` |
| Platform notes (Node.js versions, macOS 14 WebKit) | Official Playwright release notes (1.59 and 1.65) and the browser registry inside the 1.65 package | 11 Nov 2026 | Corrected: WebKit needs macOS 15+ |
| **Not run**: Firefox and WebKit | Examples were executed in Chrome only | n/a | Expected to behave the same; report any difference |
| **Not run**: CI workflows and Docker commands | Based on the official Playwright CI and Docker documentation | n/a | Run them as part of Part D7 / G |

Public demo sites can change their content at any time. If an expected value no longer matches, open the page, check the real value, and update your test.

51

## Official sources

Where to check when something changes. Playwright releases roughly every one to two months.

- Playwright docs: `https://playwright.dev/docs/intro`
- Release notes: `https://playwright.dev/docs/release-notes`
- Playwright MCP docs: `https://playwright.dev/mcp/introduction`
- Playwright CLI for agents: `https://playwright.dev/agent-cli/introduction`
- Test Agents: `https://playwright.dev/docs/test-agents`
- Source code: `https://github.com/microsoft/playwright`
- MCP standard: `https://modelcontextprotocol.io`

Course content checked against Playwright 1.65.0 and the official documentation on 11 November 2026. Practice-site facts were verified live on the same day, and runnable examples that need no login were executed in a real browser. Playwright releases roughly every 1–2 months; read the release notes when you upgrade.