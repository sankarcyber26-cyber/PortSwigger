# Lab 17: Reflected XSS in Canonical Link Tag

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab reflects user-controlled input inside a canonical link tag and escapes angle brackets.

The objective was to inject an additional HTML attribute into the canonical link tag and execute the JavaScript `alert()` function.

The intended solution works only in Google Chrome.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Opened the PortSwigger lab in Google Chrome.
2. Inspected how user-controlled input was reflected inside the canonical link tag.
3. Observed that angle brackets were escaped.
4. Identified that the input could still be used to inject additional HTML attributes.
5. Used the `accesskey` attribute to assign the `X` key as a keyboard shortcut.
6. Added an `onclick` event handler to execute JavaScript.
7. Opened the crafted URL in the browser.
8. Pressed the supported keyboard shortcut to trigger the event.
9. Successfully executed the `alert()` function and solved the lab.

## Payload

```text
?%27accesskey=%27x%27onclick=%27alert(1)
