---
layout: base.njk
title: Privacy Policy | AI Workflows
description: How AI Workflows accesses, stores, uses, and shares data.
permalink: privacy/index.html
---

# Privacy Policy

- **Product:** AI Workflows
- **Publisher:** Nick Sumner
- **Effective date:** 30/11/2026
- **Privacy contact:** [Support Portal](https://nicksumner.atlassian.net/servicedesk/customer/portal/1)

AI Workflows lets you create and run browser workflows that can read or interact with webpages and connect to services you choose. This policy explains what information the extension may access, where it is stored, and when it is sent to another service.

## At a glance

- Workflows, settings, global variables, saved content clips, and Microsoft sign-in tokens are stored in Chrome's local extension storage on your device.
- A workflow can access information from the active webpage when its steps or AI context ask for it. A configured page-load, time, or interval trigger can run that workflow automatically.
- Information is sent to an AI provider, integration, or API endpoint only when a workflow or feature you configure uses that service.
- AI Workflows does not operate a publisher-controlled backend that stores your workflows or webpage content. The extension does not send a copy of that content to the publisher by default.

## Information the extension may access

The information involved depends on the workflow you create and run. It may include:

- **Webpage information:** the active tab's URL and title; selected text; page text or HTML; headings, links, buttons, and form fields; and text or attributes from an element you select. A workflow can also use values from page fields if you configure it to extract them.
- **Workflow information:** workflow names, steps, prompts, user-provided inputs, and the outputs passed between steps.
- **Settings and credentials:** preferences and global variables you save, which may include AI provider API keys, custom API headers, webhook addresses, or other credentials.
- **Saved clips:** if you use the content viewer's save/append feature, the extension stores the clip text with its source URL, page title, and timestamp.
- **Authentication information:** if you choose Google integrations, Chrome's identity service is used to authorize the Google account you select. Microsoft integrations use Microsoft sign-in; the extension stores a Microsoft token cache in Chrome's local extension storage.

A webpage or workflow may contain personal or sensitive information. Review the page and workflow before running it, and do not include information you do not want processed by a configured service.

## How information is used

The extension uses information to perform the actions you configure, such as extracting page content, filling or interacting with page elements, generating or running workflows, saving a clip, or using a connected service. Information you choose as context for AI workflow generation or an AI step may be sent to the AI provider configured in Settings or in that workflow.

Workflows can be configured to run when a page loads, at a specific time, or at an interval. If you enable one of these triggers, the workflow may access and send the information required by its steps when the trigger runs, without you starting that run manually.

## When information is shared

AI Workflows does not sell your information. The extension does not use a publisher-operated advertising or analytics service to collect workflow content or webpage data. Information leaves your browser only when required by a feature or workflow you configure, including these cases:

- **AI providers:** prompts, page context, and workflow data you provide to an AI step or AI workflow generator are sent to the provider endpoint you select. Built-in provider options include OpenAI, Google Gemini, Azure OpenAI, OpenRouter, Ollama, Groq, Together AI, Fireworks AI, DeepInfra, Cerebras, Mistral, DeepSeek, xAI, Perplexity, SambaNova, Cohere, and Hugging Face. You can also configure a custom compatible endpoint.
- **Google services:** when you use Google integrations, the requested data is sent to Google to perform the action you selected, such as reading or updating a Google Doc or Sheet, or sending or saving a Gmail message.
- **Microsoft services:** when you use Microsoft integrations, the requested data is sent to Microsoft Graph to perform the action you selected, such as using Outlook, Excel, Word, or Teams.
- **Other integrations and endpoints:** a workflow may send or retrieve data through integrations such as Airtable, Confluence, HubSpot, Jira, Notion, Slack, or Trello, or through an API/Webhook endpoint you enter. Those endpoints may be operated by any service you choose.

Each service receives the information needed for the specific action and processes it under its own privacy policy, terms, and retention practices. Review the recipient's terms before connecting it. If a workflow sends data from one service to another—for example, passing extracted page or Google data to an AI provider—that transfer happens as part of the workflow you configure.

### Google user data

Google user data is used to provide the Google features you request. AI Workflows does not sell Google user data, use it for advertising, or use it to train generalized AI or machine-learning models. If you configure a workflow to pass Google data to another service, that service receives the data to perform the workflow action you selected. AI Workflows' access to and use of Google user data is subject to Google's [API Services User Data Policy, including its Limited Use requirements](https://developers.google.com/terms/api-services-user-data-policy).[1]

## Storage and retention

The extension stores workflows, settings, global variables, the Microsoft token cache, and saved content clips in Chrome's local extension storage. This storage is associated with your browser profile; the publisher does not receive a server-side copy through the extension. The extension does not add a separate encryption layer to values saved in Chrome's extension storage, so protect your device and Chrome profile and avoid saving credentials you do not need.

You can delete workflows, global variables, or saved clips using the relevant extension controls. You can also clear the extension's stored data through Chrome. Google and Microsoft authentication can be revoked through the relevant provider's account settings. Data sent to an AI provider, integration, or custom endpoint is subject to that recipient's retention and deletion practices; the publisher cannot delete data held by those services on your behalf.

## Network security

Built-in service integrations use their configured provider endpoints. The API/Webhook step accepts both `https://` and `http://` addresses. Use HTTPS for external endpoints, especially when sending personal information or credentials; HTTP does not provide the same protection for data in transit.

## Changes to this policy

If the extension's data practices change, this page will be updated. The effective date above should be changed when a revised policy takes effect. If a change adds a new use of Google user data, users will be informed and asked to consent before that new use begins.[1]

## Contact

For privacy questions or requests, contact **Nick Sumner** at [Support Portal](https://nicksumner.atlassian.net/servicedesk/customer/portal/1).

## Sources

[1] https://developers.google.com/terms/api-services-user-data-policy — Google API Services User Data Policy
