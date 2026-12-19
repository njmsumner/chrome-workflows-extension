# Page Action

## Overview

Use **Action** to control a webpage, manage browser tabs, or display and save workflow results. Some actions work with the active webpage; others work with browser tabs or the extension sidebar.

<img src="../../img/Action.png" alt="Page Action Step" />

## Simple examples

- Fill a webpage's search box and press Enter.
- Wait for search results to appear, then save a summary in **View Content**.
- Show a workflow result in the sidebar.

## Before you start

Actions that interact with webpage content need an active website tab. Chrome's built-in pages and blank tabs cannot be controlled this way. For **Click Element**, **Update Field**, **Wait for Selector**, or **Key Press**, click **View Element** and select the page item instead of typing its CSS selector yourself.

## Choose an action

Select an action from the **Action** menu:

- **Show in Sidebar** displays text or workflow results in the sidebar's **Result** area.
- **Append Content** saves text in **View Content**, where you can review, copy, or download saved clippings.
- **Navigate to URL** opens a web address in the active tab. Only HTTP or HTTPS addresses are supported; relative URLs must start with a leading slash (`/`), such as `/dashboard`, to resolve against the active tab's base domain.
- **Switch to Tab** activates a tab by its web address or title. If you provide a web address that is not already open, it opens in a new tab.
- **Close Tab** closes a tab that matches the address or title you enter.
- **Refresh Tab** reloads the active tab.
- **Click Element** clicks a selected page item, such as a button or link.
- **Update Field** enters text into one page field.
- **Update Multiple Fields** enters text into several fields at once. This option requires a structured list of fields and values.
- **Wait/Delay** pauses the workflow for the number of seconds you enter.
- **Wait for Selector** waits up to 10 seconds for a page element to appear.
- **Key Press** sends a supported key, such as Enter or Tab, to the active field or selected page item.

**Auto** uses a JSON action payload provided by the immediately preceding workflow step to determine and perform an action. It requires that step to output a valid JSON action payload.

## Configure the selected action

1. Choose the action you want to perform.
2. If the form shows **CSS Selector**, use **View Element** to select the page item. This is needed for actions such as clicking an item, updating a field, or waiting for an item to appear.
3. If the form shows **Value Template**, enter the text, web address, delay, or key required by that action. You can include results from earlier workflow steps.

When you use **Append Content**, choose **View Content** to open the saved clippings.

## Example: automate a website sign-in

The built-in **Automated Website Login** workflow demonstrates a sequence of page actions. Adapt the selectors to the website's actual form:

1. **Navigate to URL** — open the sign-in page.
2. **Wait for Selector** — wait for the username field, such as `#username`.
3. **Update Multiple Fields** — fill the username and password fields. For example, use `{{globals.login_username}}` and `{{globals.login_password}}` as the values for `#username` and `#password`.
4. **Click Element** — select the submit button, such as `button[type="submit"]`.
5. **Wait for Selector** — wait for an element that appears after sign-in, such as `#dashboard`.

Save reusable values in **Settings → Global Variables** to avoid placing credentials directly in workflow step text. **Global Variables are stored in Chrome local storage; they are not an encrypted password vault.** Only store credentials there if you accept that storage risk. Website forms differ, and some sign-in flows require additional steps such as multi-factor authentication or a CAPTCHA.
