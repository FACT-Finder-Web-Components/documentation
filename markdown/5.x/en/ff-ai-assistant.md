> **Beta:** This component is currently in beta.
> Its features, behavior, and configuration may change.


## Overview

The AI Shopping Assistant turns product discovery into a natural conversation.
It supports text interaction, product suggestions, and guided follow-up prompts while handling API communication and tracking behind the scenes.

The Assistant supports one conversation at a time.
Starting a new conversation replaces the current one.
The conversation is stored in the browser, allowing shoppers to continue where they left off after page reloads or navigation.

**Use it with or without other Web Components.**
The Assistant is part of the FactFinder Web Components library.
Existing Web Components integrations can add it alongside other components, while integrations that use only the Assistant do not require any other Web Components.


## Before you start

If you already use FactFinder Web Components, most of the setup will be familiar.
The Assistant adds two new elements and some component-specific configuration.

If you intend to use only the Assistant, review the core library setup first:

- [Install the library](/documentation/5.x/install-dist) (Manual installation)
- [Include Web Components in your page](/documentation/5.x/include-scripts)
- [Basic configuration](/api/5.x/core-configuration) (partially relevant when using only the Assistant)


## HTML setup

```html
<head>
    <style>
        [unresolved] {
            display: none;
        }
    </style>
</head>

<body>
    <ff-ai-assistant unresolved></ff-ai-assistant>

    <ff-ai-assistant-launcher class="custom-floating" unresolved></ff-ai-assistant-launcher>
</body>
```

Add the `unresolved` attribute to every Assistant element and define the corresponding style rule in the document `head`.
This ensures the rule is available before the elements render and keeps components hidden during initialization.

`ff-ai-assistant` provides the complete chat interface.
Use exactly one instance per page.
You can customize its markup with custom templates and adapt its appearance with CSS.

`ff-ai-assistant-launcher` renders a button that opens the chat window.
You can add any number of launchers and place them wherever an entry point is needed—for example, as a floating button or inside a suggestion popup.

In this example, the `custom-floating` class positions the launcher in a corner of the viewport.
CSS customization is covered later.


## JavaScript configuration

```javascript
document.addEventListener(`ffCoreReady`, ({ factfinder, init }) => {
    init({
        // Include `ff` only when using other FactFinder Web Components.
        ff: {
            url: `https://your-instance.fact-finder.com/fact-finder`,
            channel: `your-channel`,
            apiKey: `your.apiKey`,
        },
        ffParams: {
            // Provide the shop's user ID when available.
            userId: `<USER-ID-PROVIDED-BY-YOUR-SHOP>`,
        },
        appConfig: {
            // Configure the locale and currency used for prices in product suggestions.
            locale: `en-GB`,
            formatOptions: {
                style: `currency`,
                currency: `GBP`,
            },
        },
    });

    // Use the AI Assistant-specific URL, channel, and API key.
    // These values differ from those in `ff`.
    factfinder.components.aiAssistant.config({
        url: `https://your-assistant-instance.ai`,
        channel: `your-assistant-channel`,
        apiKey: `your-assistant-apiKey`,
    });
});
```


### Sandbox mode

Sandbox mode lets your application take control of data persistence and navigation instead of leaving these operations to Web Components.
Through custom listeners, your application reads and writes the Assistant’s session and history data and handles navigation.

> **Caution:** Sandbox mode is intended for edge cases and is not recommended for most integrations.
> Leave it disabled unless your application needs to manage these operations itself.

- **History and state listeners** are invoked whenever the Assistant would otherwise read from or write to browser storage.
- **The navigation listener** is a Web Components-wide hook.
  For the Assistant, it is invoked when a shopper clicks a product suggestion, unless they open it in a new browser tab.

> **Important:** Treat the exchanged session and history data as opaque.
> Store and return it unchanged; do not modify its contents or structure.


#### Example

This schematic example illustrates the required listeners.
Your actual integration will likely look different, depending on your application’s architecture.

```javascript
document.addEventListener(`ffCoreReady`, ({ factfinder, init }) => {
    init({
        ff: {},  // Section omitted for brevity.

        appConfig: {
            sandboxMode: true,
        },
    });

    factfinder.components.aiAssistant.config({
        // URL, channel, and API key as shown above.
    });

    factfinder.components.aiAssistant.sandboxed.setHistoryReadWriteListeners({
        read: () => yourApp.getAiAssistantHistory(),
        write: history => yourApp.storeAiAssistantHistory(history),
    });

    factfinder.components.aiAssistant.sandboxed.setStateReadWriteListeners({
        read: () => yourApp.getAiAssistantState(),
        write: state => yourApp.storeAiAssistantState(state),
    });

    factfinder.routing.setNavigateListener((url, origin) => {
        yourApp.navigate(url);
    });
});
```


## `ff-ai-assistant`

The `ff-ai-assistant` component provides the text-based interaction between the shopper and the Assistant.
In addition to conversational responses, it can render product suggestions and predefined follow-up prompts.
These prompts appear as selectable buttons, allowing shoppers to clarify or refine their request without typing a full response.

A built-in **Start new chat** button lets shoppers replace the current conversation and begin a new one.

If an error occurs during a conversation, the component displays an error message in the chat.
If the error is irrecoverable—for example, because the session has expired—the component stops accepting further input.
The shopper must start a new chat to continue.


### Interface texts and localization

Customize the Assistant’s labels by passing a dictionary of strings to `setStrings`.
Any field you omit falls back to its default English text.
You can override individual labels or supply a complete translation in any language; there is no separate language-switching setting.

These strings affect only the component’s interface, not the language of the conversation.

Set the strings immediately after configuring the component.
You can also call `setStrings` at any time and as often as needed at runtime; the component updates immediately.
Call `setStrings` with an empty object to reset all labels to their default English texts.

The example below lists all default values.
These texts are used automatically if you do not call `setStrings`.

```javascript
document.addEventListener(`ffCoreReady`, ({ factfinder }) => {
    // Library initialization omitted for brevity.

    factfinder.components.aiAssistant.config({
        // URL, channel, and API key as shown above.
    });

    // Default English texts; override only the fields you want to change.
    factfinder.components.aiAssistant.setStrings({
        title: `AI Shopping Assistant`,
        startNew: `Start new chat`,
        inputPlaceholder: `Ask me anything...`,
        errorUnavailable: `The assistant is temporarily unavailable. Please try again later.`,
        errorExpired: `Your previous session has expired. Start a new chat to keep exploring.`,
        errorGeneric: `Some error occurred. Please try again or start a new chat.`,
    });

    // Reset all labels to their default English texts.
    // factfinder.components.aiAssistant.setStrings({});
});
```


### Visibility state

The `opened` attribute is read-only: the component adds it while the Assistant is visible and removes it when the Assistant is closed.

The attribute does not control visibility by itself.
Add a CSS rule that hides the element when `opened` is absent:

```css
ff-ai-assistant {
    visibility: hidden;
}
ff-ai-assistant[opened] {
    visibility: visible;
}
```

For a quick start, use the complete example stylesheet at the end of this guide.
It includes the required visibility rules, can be copied as-is, and provides a starting point for adapting the Assistant to your storefront.


### Custom templates

The `ff-ai-assistant` component is fully functional with its default templates.
Custom templates replace specific content, not the component’s overall structure.
Specify only the templates you want to override.

For template syntax and helpers, see [Template engine](/documentation/5.x/template-engine).
The `$` helper formats prices; see [Formatting and localization](/documentation/5.x/formatting).


#### Declaring templates

Place custom templates directly inside `ff-ai-assistant`.
Each template’s role identifies which part of the component it customizes.
These are template roles, not native Web Component slots.
Supported formats are checked in this order; the first match wins:

1. `<template data-role="…">` (recommended).
2. `<script type="text/ff-compat-template" data-role="…">`.
3. An element with `data-compat-template-role="…"` containing the template markup in an HTML comment.

- **Defaults:** Roles without a custom template use the default.
- **Empty templates:** An empty template renders no content for its role.
  For `close` and `send`, only the button’s contents are removed; the button itself and its click handler remain.
- **Initialization:** Templates are read when the component is first connected, then removed from the DOM.
- **Duplicates:** If multiple templates match a role, only the first is used, without a warning.

The example below reproduces the default templates for all supported roles.
It produces the same output as leaving `ff-ai-assistant` without any custom templates.

```html
<ff-ai-assistant unresolved>
    <!-- Header -->
    <template data-role="assistantIcon">{{{icon}}}</template>
    <template data-role="title"><span>{{title}}</span></template>
    <template data-role="close">{{{icon}}}</template>

    <!-- Body -->
    <template data-role="product">
        <a href="{{lookup record fieldRoles.deeplink}}">
            <img src="{{lookup record fieldRoles.imageUrl}}">
            <div class="ffw-assistant-product-info">
                <div class="ffw-assistant-brand">{{lookup record fieldRoles.brand}}</div>
                <div class="ffw-assistant-title">{{lookup record fieldRoles.productName}}</div>
                <div class="ffw-assistant-price">{{$ (lookup record fieldRoles.price)}}</div>
            </div>
        </a>
        <div class="ffw-assistant-summary">{{summary}}</div>
    </template>

    <!-- Footer -->
    <template data-role="send">{{{icon}}}</template>
</ff-ai-assistant>
```


#### Roles

| Role | Available data | Notes |
| --- | --- | --- |
| `assistantIcon` | `icon` (default SVG) | Use `{{{icon}}}` with triple curly braces to render the SVG. |
| `title` | `title` (localized string) | Include `{{title}}` to retain updates through `setStrings`. |
| `close` | `icon` (default SVG) | Use `{{{icon}}}` with triple curly braces to render the SVG. |
| `product` | `record`, `summary`, `fieldRoles` | See data details below. |
| `send` | `icon` (default SVG) | Use `{{{icon}}}` with triple curly braces to render the SVG. |

> **Product links:** A custom `product` template must contain an `<a>` element with an `href` pointing to the product for the card to be clickable and tracked.

The `product` template receives:

- `record`: The product’s field values, keyed by the shop’s field names—for example, `{{record.Title}}`, `{{$ record.Price}}`, and `{{record.Deeplink}}`.
- `summary`: The AI-generated text about the product.
  Always use double curly braces (`{{summary}}`) to escape HTML and help prevent cross-site scripting (XSS).
  Do not use triple curly braces.
- `fieldRoles`: The configured field roles.
  Use these to keep templates independent of the shop’s field names, as in the default template: `{{lookup record fieldRoles.brand}}`.


## `ff-ai-assistant-launcher`

The `ff-ai-assistant-launcher` supports two modes.
You can add any number of launchers, and each launcher can use either mode.
In both modes, a launcher opens the chat window and either starts a new conversation or resumes an existing one.

Launcher components have no built-in language configuration.
To localize launcher text, define custom HTML templates in the desired language.


### Standalone

Standalone is the default and requires no component configuration.
This mode is intended for a floating button, which automatically disappears while the chat window is open.
The example stylesheet includes positioning rules for `.custom-floating`.
The class is only a styling hook—you can rename it or omit it entirely when using your own styles.

```html
<ff-ai-assistant-launcher class="custom-floating" unresolved></ff-ai-assistant-launcher>
```


### Search box integration

To connect a launcher to a search box, set its `for` attribute to the `id` of the target text box.

- **Prompt handling:** The current search term becomes the first prompt in a new conversation or the next prompt in an ongoing conversation.
- **Placement:** A launcher with a `for` attribute is treated as integrated rather than floating and remains visible while the chat window is open.

```html
<input id="product-search" type="search">

<ff-ai-assistant-launcher for="product-search" unresolved></ff-ai-assistant-launcher>
```


### Query sync

Query sync lets you display the search box’s current value on the launcher button, updating in real time as the shopper types.
For example, while they type “t-shir”, the button could display “Ask Assistant for ‘t-shir’”.

Displaying the query requires a custom template containing `{{query}}`; the default template does not display it.
See **Custom template** below for details.

Changing `for` automatically updates `{{query}}` to the last query dispatched for that ID, which may be empty.


#### With `ff-searchbox`

Query synchronization with `ff-searchbox` requires no JavaScript.
Give the search box an `id` and reference it in the launcher’s `for` attribute:

```html
<ff-searchbox id="main-search" unresolved>
    <!-- Search box content -->
</ff-searchbox>

<ff-ai-assistant-launcher for="main-search" unresolved>
    Ask Assistant {{query}}
</ff-ai-assistant-launcher>
```


#### With other search boxes

For other input elements, call `factfinder.notifications.dispatchSearchboxQuery(searchboxId, query)` whenever the query changes.
Use the ID of the dispatching search box.
`searchboxId` must be a non-empty string.
`query` must be a string (including an empty string) or `undefined`.
The function throws if either parameter is invalid.

```javascript
searchInput.addEventListener(`input`, () => factfinder.notifications.dispatchSearchboxQuery(searchInput.id, searchInput.value));
```

Also dispatch the query after setting the input’s value programmatically, since this does not fire an `input` event:

```javascript
searchInput.value = `running shoes`;
factfinder.notifications.dispatchSearchboxQuery(searchInput.id, searchInput.value);
```

Queries are dispatched by `ff-searchbox` or your own code, independently of any launchers.
A launcher added later receives the last query dispatched for its `for` ID.


### Custom template

You can define a custom HTML template for a launcher.
The component renders its own `<button type="button">`; the template defines only its content.
Do not include a `<button>` element in the template.
Leave the `ff-ai-assistant-launcher` element empty to use the default template.

Style the button with `ff-ai-assistant-launcher button`.
Custom attributes such as `class`, `id`, and `aria-*` cannot be added to the generated button.

To include the default icon, use the optional `{{{icon}}}` data binding.
Keep all three opening and closing braces; the binding renders the sparkles SVG icon as raw HTML.

The examples below reproduce the default templates for both launcher modes: the first applies when `for` is absent, and the second when `for` is present.

```html
<ff-ai-assistant-launcher unresolved>
    {{{icon}}}AI Assistant
</ff-ai-assistant-launcher>

<ff-ai-assistant-launcher for="search-box" unresolved>
    {{{icon}}}Open in Assistant
</ff-ai-assistant-launcher>
```

The `{{query}}` binding provides the current query of the search box linked through `for`, HTML-escaped.
Set up **Query sync** as described above to keep it up to date.
Use `{{#if query}}…{{else}}…{{/if}}` to provide fallback content when the query is empty:

```html
<ff-ai-assistant-launcher for="search-box" unresolved>
    {{{icon}}}{{#if query}}Ask about {{query}}{{else}}Open in Assistant{{/if}}
</ff-ai-assistant-launcher>
```


## Example stylesheet

Use the stylesheet below for a quick start.
It includes the Assistant’s visibility rules and styling for a floating launcher, and can be adapted to match your storefront.
Keep the `[unresolved]` rule from the basic setup in the document `head` so it is available before the components initialize.

```css
ff-ai-assistant,
ff-ai-assistant-launcher {
    --default-font-family: sans-serif;

    --font-size: 16px;
    --font-weight-normal: 400;
    --font-weight-medium: 500;
    --font-weight-semibold: 600;
    --leading-relaxed: 1.625;
    --leading-snug: 1.375;
    --text-base: 1rem;
    --text-sm: .875rem;
    --text-sm--line-height: calc(1.25 / .875);
    --text-xs: .75rem;
    --text-xs--line-height: calc(1 / .75);

    --color-assistant-background: #fff;
    --color-background: #f5f3ee;
    --color-border: #1a1a181a;
    --color-warning: #f00;
    --color-white: #fff;
    --color-foreground: #1a1a18;
    --color-foreground-disabled: #babab9;
    --color-muted-foreground: #888880;
    --color-secondary: #eceae4;

    --shadow: 0 10px 15px -3px #0000001a, 0 4px 6px -4px #0000001a;

    --assistant-width: 372px;
    --radius: .5rem;
    --spacing: .25rem;
    --scrollbar-width: thin;

    --default-transition-duration: .15s;
    --slide-in-duration: 400ms;
}

ff-ai-assistant,
ff-ai-assistant-launcher {
    font-family: var(--default-font-family);
    font-size: var(--font-size);
}
ff-ai-assistant button,
ff-ai-assistant-launcher button {
    font: inherit;
    color: inherit;
    cursor: pointer;
}
ff-ai-assistant input,
ff-ai-assistant-launcher input {
    font: inherit;
    color: inherit;
}

ff-ai-assistant-launcher {
    background-color: var(--color-foreground);
    border-radius: var(--radius);
    color: var(--color-background);
    font-size: var(--text-sm);
    font-weight: var(--font-weight-medium);
    line-height: var(--text-sm--line-height);
    z-index: 999;
}
ff-ai-assistant-launcher[for] {
    display: inline-block;
}
/* Add .custom-floating to ff-ai-assistant-launcher to position it as a floating button. The component does not add this class automatically. */
ff-ai-assistant-launcher.custom-floating {
    bottom: calc(var(--spacing) * 6);
    box-shadow: var(--shadow);
    position: fixed;
    right: calc(var(--spacing) * 6);
}
ff-ai-assistant-launcher button {
    align-items: center;
    background: none;
    border: none;
    display: flex;
    gap: calc(var(--spacing) * 2);
    justify-content: center;
    padding: calc(var(--spacing) * 2) calc(var(--spacing) * 4);
}

ff-ai-assistant,
ff-ai-assistant * {
    border: 0 solid;
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
ff-ai-assistant {
    background-color: var(--color-assistant-background);
    border-left: 1px solid var(--color-border);
    color: var(--color-foreground);
    display: flex;
    flex-direction: column;
    height: 100vh;
    padding: 0 calc(var(--spacing) * 2);
    position: fixed;
    right: 0;
    top: 0;
    transform: translateX(100%);
    transition: transform var(--slide-in-duration) ease, visibility var(--slide-in-duration) allow-discrete;
    visibility: hidden;
    width: var(--assistant-width);
    z-index: 9999;
}
ff-ai-assistant[opened] {
    transform: translateX(0);
    visibility: visible;
}
@starting-style {
    ff-ai-assistant[opened] {
        transform: translateX(100%);
    }
}
ff-ai-assistant button {
    background-color: transparent;
    cursor: pointer;
    font-size: var(--text-base);
    font-weight: var(--font-weight-medium);
    line-height: 1.5;
    transition-duration: var(--default-transition-duration);
}
ff-ai-assistant button:not(:disabled):hover {
    transition-duration: var(--default-transition-duration);
}
ff-ai-assistant button:disabled {
    cursor: default;
}
ff-ai-assistant .ffw-assistant-header {
    align-items: center;
    border-bottom: 1px solid var(--color-border);
    display: flex;
    font-size: var(--text-sm);
    font-weight: var(--font-weight-semibold);
    justify-content: space-between;
    padding: calc(var(--spacing) * 3.5) calc(var(--spacing) * 4);
}
ff-ai-assistant .ffw-assistant-header .ffw-assistant-title-container {
    align-items: center;
    display: flex;
    gap: calc(var(--spacing) * 2.5);
}
ff-ai-assistant .ffw-assistant-header .ffw-assistant-icon {
    align-items: center;
    background-color: var(--color-foreground);
    border-radius: 9999px;
    color: var(--color-background);
    display: flex;
    height: calc(var(--spacing) * 7);
    justify-content: center;
    width: calc(var(--spacing) * 7);
}
ff-ai-assistant .ffw-assistant-header button.ffw-assistant-close {
    border-radius: .25rem;
    color: var(--color-muted-foreground);
    line-height: .5;
    padding: calc(var(--spacing) * 1.5);
}
ff-ai-assistant .ffw-assistant-header button.ffw-assistant-close:hover {
    background-color: var(--color-secondary);
    color: var(--color-foreground);
}

ff-ai-assistant .ffw-assistant-body {
    display: flex;
    flex-direction: column;
    flex-grow: 1;
    overflow-y: auto;
    padding: calc(var(--spacing) * 4);
    scrollbar-width: var(--scrollbar-width);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-text {
    align-self: flex-start;
    border-radius: calc(var(--radius) + 4px);
    font-size: var(--text-sm);
    line-height: var(--leading-relaxed);
    margin-bottom: calc(var(--spacing) * 3);
    max-width: 88%;
    padding: calc(var(--spacing) * 2.5) calc(var(--spacing) * 3.5);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-text.ffw-assistant-from-user {
    align-self: flex-end;
    background-color: var(--color-foreground);
    border-bottom-right-radius: calc(var(--radius) - 4px);
    color: var(--color-background);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-text.ffw-assistant-from-assistant {
    background-color: var(--color-secondary);
    border-bottom-left-radius: calc(var(--radius) - 4px);
}

ff-ai-assistant .ffw-assistant-body .ffw-assistant-loader {
    display: flex;
    gap: calc(var(--spacing) * 1.5);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-loader .ffw-assistant-bouncy-dot {
    background-color: var(--color-muted-foreground);
    width: calc(var(--spacing) * 1.5);
    height: calc(var(--spacing) * 1.5);
    animation: ff-assistant-dotbounce 1.2s ease-in-out infinite;
    border-radius: 100%;
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-loader .ffw-assistant-bouncy-dot:nth-child(2) {
    animation-delay: .2s;
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-loader .ffw-assistant-bouncy-dot:nth-child(3) {
    animation-delay: .4s;
}
@keyframes ff-assistant-dotbounce {
    0%, 60%, 100% { transform: translateY(0); }
    30% { transform: translateY(-5px); }
}

ff-ai-assistant .ffw-assistant-body .ffw-assistant-product {
    font-size: var(--text-xs);
    margin-bottom: calc(var(--spacing) * 3);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product a {
    align-items: center;
    background-color: var(--color-background);
    border: 1px solid var(--color-border);
    border-radius: calc(var(--radius) + 4px);
    color: inherit;
    display: flex;
    gap: calc(var(--spacing) * 3);
    padding: calc(var(--spacing) * 2.5);
    text-decoration: none;
    transition-duration: var(--default-transition-duration);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product a:hover {
    background-color: color-mix(in oklab, var(--color-secondary) 40%, transparent);
    transition-duration: var(--default-transition-duration);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product img {
    background-color: var(--color-white);
    border-radius: var(--radius);
    height: calc(var(--spacing) * 12);
    object-fit: contain;
    vertical-align: middle;
    width: calc(var(--spacing) * 12);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product .ffw-assistant-product-info {
    overflow-x: hidden;
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product .ffw-assistant-brand {
    color: var(--color-muted-foreground);
    font-size: 10px;
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product .ffw-assistant-title {
    font-weight: var(--font-weight-medium);
    line-height: var(--leading-snug);
    overflow-x: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product .ffw-assistant-price {
    font-weight: var(--font-weight-semibold);
    line-height: var(--text-xs--line-height);
    margin-top: calc(var(--spacing) * .5);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-product .ffw-assistant-summary {
    color: var(--color-muted-foreground);
    line-height: var(--leading-relaxed);
    margin-top: var(--spacing);
    padding-inline: var(--spacing);
}

ff-ai-assistant .ffw-assistant-body .ffw-assistant-clarification-block {
    display: flex;
    flex-wrap: wrap;
    gap: calc(var(--spacing) * 1.5);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-clarification-block button {
    background-color: var(--color-background);
    border: 1px solid var(--color-border);
    border-radius: 9999px;
    font-size: var(--text-xs);
    font-weight: var(--font-weight-medium);
    line-height: var(--text-xs--line-height);
    padding: calc(var(--spacing) * 1.5) calc(var(--spacing) * 3);
}
ff-ai-assistant .ffw-assistant-body .ffw-assistant-clarification-block button:hover {
    border-color: color-mix(in oklab, var(--color-foreground) 40%, transparent);
}

ff-ai-assistant .ffw-assistant-body > :last-child {
    margin-bottom: calc(var(--spacing) * 6);
}

ff-ai-assistant .ffw-assistant-body .ffw-assistant-spacer {
    margin-bottom: 0;
}

ff-ai-assistant .ffw-assistant-footer {
    align-items: center;
    border-top: 1px solid var(--color-border);
    display: flex;
    flex-direction: column;
    gap: calc(var(--spacing) * 2);
    padding: calc(var(--spacing) * 3);
}
ff-ai-assistant .ffw-assistant-footer form {
    width: 100%;
}
ff-ai-assistant .ffw-assistant-footer fieldset {
    align-items: center;
    display: flex;
    gap: calc(var(--spacing) * 2);
}
ff-ai-assistant .ffw-assistant-footer form .ffw-assistant-input-wrapper {
    position: relative;
    flex-grow: 1;
}
ff-ai-assistant .ffw-assistant-footer form input {
    background-color: var(--color-secondary);
    border: 1px solid transparent;
    border-radius: var(--radius);
    font-size: var(--text-sm);
    font-weight: var(--font-weight-normal);
    line-height: var(--text-sm--line-height);
    outline-style: none;
    padding: calc(var(--spacing) * 2) calc(var(--spacing) * 3);
    transition-duration: var(--default-transition-duration);
    width: 100%;
}
ff-ai-assistant .ffw-assistant-footer form .ffw-assistant-charlimit-counter {
    color: var(--color-muted-foreground);
    font-size: var(--text-xs);
    position: absolute;
    right: 0;
    top: calc(100% + 2px);
}
ff-ai-assistant .ffw-assistant-footer form .ffw-assistant-charlimit-counter.ffw-assistant-charlimit-exceeded {
    color: var(--color-warning);
    font-weight: var(--font-weight-semibold);
}
ff-ai-assistant .ffw-assistant-footer form input:focus {
    border-color: color-mix(in oklab, var(--color-foreground) 30%, transparent);
    transition-duration: var(--default-transition-duration);
}
ff-ai-assistant .ffw-assistant-footer form button {
    background-color: var(--color-foreground);
    border-radius: var(--radius);
    color: var(--color-background);
    line-height: .5;
    padding: calc(var(--spacing) * 2);
}
ff-ai-assistant .ffw-assistant-footer form button:not(:disabled):hover {
    background-color: color-mix(in oklab, var(--color-foreground) 80%, transparent);
}
ff-ai-assistant .ffw-assistant-footer form button:disabled {
    cursor: default;
    background-color: var(--color-foreground-disabled);
}
ff-ai-assistant .ffw-assistant-footer button.ffw-assistant-restart {
    color: var(--color-muted-foreground);
    font-size: var(--text-xs);
    line-height: var(--text-xs--line-height);
    margin-top: calc(var(--spacing) * 2);
    padding: var(--spacing);
    text-align: center;
}
ff-ai-assistant .ffw-assistant-footer button.ffw-assistant-restart:not(:disabled):hover {
    color: var(--color-foreground);
}

ff-ai-assistant .ffw-assistant-error {
    color: var(--color-muted-foreground);
    font-size: var(--text-sm);
    font-style: italic;
    margin: calc(var(--spacing) * 12) 0;
    text-align: center;
}
ff-ai-assistant button.ffw-assistant-error-restart {
    background-color: var(--color-foreground);
    border-radius: var(--radius);
    color: var(--color-background);
    font-size: var(--text-sm);
    font-weight: var(--font-weight-medium);
    line-height: var(--text-sm--line-height);
    padding: calc(var(--spacing) * 2.5) 0;
}
ff-ai-assistant button.ffw-assistant-error-restart:not(:disabled):hover {
    background-color: color-mix(in oklab, var(--color-foreground) 85%, transparent);
}
ff-ai-assistant button.ffw-assistant-error-restart:disabled {
    background-color: var(--color-foreground-disabled);
}
```
