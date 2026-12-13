# Lab 10: DOM XSS in document.write Sink Using location.search Inside a Select Element

## Platform
PortSwigger Web Security Academy

## Difficulty
Practitioner

## Vulnerability
DOM-Based Cross-Site Scripting (DOM XSS)

## Source
`location.search` — `storeId` parameter

## Sink
`document.write()`

## Lab Objective
Understand how user-controlled URL parameters can break out of a select element and trigger JavaScript execution.

## Vulnerable Functionality
Product page — Stock checker.

## Payload Used
```html
"></select><img src=1 onerror=alert(1)>
```

## Practical Steps
1. Open a product page and inspect the stock checker functionality.
2. Identify how the `storeId` parameter is extracted from `location.search`.
3. Add a random value to the `storeId` parameter.
4. Inspect the dropdown and observe where the value is inserted.
5. Study how the input is written inside the select element using `document.write()`.
6. Verify the XSS behavior in the authorized lab.

## Root Cause
The application passes user-controlled URL data into `document.write()` without safely handling the HTML context.

## Security Impact
An attacker may execute JavaScript in a victim's browser.

## Remediation
- Avoid using `document.write()` with untrusted input.
- Use safe DOM APIs such as `textContent`.
- Validate and safely handle URL parameters.
- Apply context-aware output encoding.

## Status
Solved
