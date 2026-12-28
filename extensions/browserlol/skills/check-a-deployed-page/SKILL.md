---
name: check-a-deployed-page
description: Check your own web page after a deployment in a real cloud browser and report what is broken, with failed requests, console messages and screenshots as evidence. Use after a deploy, for a preview or staging URL, or when the user asks whether a page or form still works. Needs the Browser.lol MCP server and a URL the server can reach from the internet.
---

# Check a deployed page

Open the deployed page like a visitor, walk through the path that matters, and report what broke with evidence. This finds what unit tests miss: a missing asset, a wrong API origin, a CORS error, a form that no longer submits.

Only for sites the user owns or may test. Not a load test and not a security scan.

## 1. Settle what to check

Work out from the conversation and the repository, and ask only for what is missing:

- **URL.** A preview, staging or production address. `localhost` and private networks are not reachable from the cloud browser.
- **Path.** The one flow that matters, such as sign-up or checkout. Without one, use what the last commits changed.
- **Side effects.** Whether the form may really be submitted. On production, stop before the last step unless the user agreed: a sent form can create an account, an order or a mail.

Write down in one line each what you expect to see. That is what you compare with later.

## 2. Open the page

1. Call `browser_session_list`. If its note says you work only in a session the user keeps open, use the one marked `open_in_user_browser`, or ask the user to start one. Pass its `session_id` on every call.
2. `browser_navigate` to the URL, and give the user the live view link.
3. Check that this is the new version: a build number, a changed text or an asset name. An old version is a finding, not a page to test on.

## 3. Read the first load

| Call | Look for |
|---|---|
| `browser_inspect` kind `network`, `failed_only: true` | Requests that failed or answered 400 or more. Note method, URL and status. |
| `browser_inspect` kind `console`, `level: "error"` | Browser messages: blocked by CORS or CSP, mixed content, deprecations. |
| `browser_screenshot` | Broken layout, missing images, a consent banner over the button. |

The console kind holds the browser's own messages. The page's `console.*` calls are not in it.

Separate your own failures from third parties: a blocked ad or analytics request rarely matters, a failed request to your own API does.

## 4. Walk the path

Do each step as a visitor would, with `browser_click`, `browser_fill_form` and `browser_select_option`.

1. Try one invalid input first. The form should say what is wrong.
2. Fill in valid test data that is clearly marked as a test. Never real personal data.
3. Submit only if step 1 allowed it.
4. After each step compare the page with what you expected, and read the failed requests again.

A login or a one-time code belongs to the user, and so does a captcha you cannot get past: `browser_ask_user`.

If something fails, repeat it once after `browser_navigate` with `action: "reload"`. A failure that comes back is a finding; one that does not is reported as unstable.

## 5. Check the narrow screen

A session's screen size is fixed when it starts, at least 320 x 480. If your account may start sessions and the change touched the layout, open the page once more with `browser_session_create` and `screen: {"width": 390, "height": 844}`. This is a narrow desktop window, not a phone: touch and mobile browsers are not covered.

## 6. Find the cause

For each finding look in the repository for where it comes from: the request's URL, the component that renders the step, the last commit that touched it. Say when you only suspect a cause. Do not change code unless the user asked for a fix.

## 7. Report

```
Checked: <URL>, version <build or commit>, <date and time>
Result: works | works with problems | broken

1. <What a visitor notices>
   Step: <how to get there>
   Evidence: POST /api/signup answered 500 | console: <message> | screenshot
   Likely cause: <file:line or "unknown">

Not checked: <what you left out and why>
```

Put what blocks a visitor first. If nothing broke, say what you tried, so the user can judge how much that means. Close a session you started with `browser_session_close`.
