# GrabDocs Jest + Playwright Test Project

This project lets you run an end‑to‑end browser test against **https://grabdocs.com** using **Jest** as the test runner and **Playwright** to control the browser.

You can open it in **Visual Studio Code on your Mac**, run the tests, and show your professor the browser logging in and walking through the features.

## 1. Prerequisites

- Node.js installed (you can check with: `node -v` and `npm -v`)
- A GrabDocs test account (the username and password your professor wrote on the board)

## 2. Setup

1. Unzip this folder somewhere on your Mac.
2. Open the folder in **Visual Studio Code**.
3. In a terminal inside that folder, run:

   ```bash
   npm install
   npx playwright install
   ```

4. Create a file called `.env` in the root of the project (same folder as `package.json`) and put:

   ```bash
   GRABDOCS_EMAIL=the_username_from_your_professor
   GRABDOCS_PASSWORD=the_password_from_your_professor
   ```

   > Do **not** commit this file to GitHub because it contains login info.

## 3. Running the test

In the same folder, run:

```bash
npm test
```

What will happen:

- Jest will start.
- Playwright will open a real Chromium browser window (not headless).
- It will go to `https://grabdocs.com`, click the **Get started for free** button, and try to log in using the credentials in your `.env` file.
- After login, it will run the sample flow in `tests/grabdocs.test.js`.

## 4. Editing the sleep function and feature steps

At the top of `tests/grabdocs.test.js` there is a helper:

```js
async function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}
```

You can call `await sleep(2000);` anywhere you want the test to pause for 2 seconds so your professor can see what is happening.

The body of the main test has commented examples for each feature (Upload, Download, Chat, etc.).

Use **Inspect Element** in your browser to find the exact button/link text or CSS selectors, then replace the example lines like:

```js
// await page.click('text=Upload');
```

with selectors that match the real GrabDocs UI.

## 5. Common issues

- **Selectors not found**: If Jest/Playwright throws an error saying it cannot find a button or link, it means the selector string in `page.click(...)` needs to be updated.
- **Env vars missing**: If you forget the `.env` file, the test will stop and tell you to add `GRABDOCS_EMAIL` and `GRABDOCS_PASSWORD`.

Once you tweak the selectors, you should be able to demo:

1. The browser opens.
2. It logs in with the class account.
3. It visits the features you show in your list, using the `sleep()` pauses so you can explain each one.

Good luck on your presentation!
