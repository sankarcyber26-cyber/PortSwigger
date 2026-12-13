# Lab 03: DOM XSS in document.write Sink Using location.search

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
DOM-Based Cross-Site Scripting (DOM XSS)

## Source
`location.search`

## Sink
`document.write()`

## Lab Objective
Exploit the DOM-based XSS vulnerability to execute JavaScript using the search query parameter.

## Payload Used
```html
"><svg onload=alert(1)>
```

## Practical Steps
1. Enter a random alphanumeric string in the search box.
2. Inspect the page element using browser Developer Tools.
3. Observe that the search string is inserted into an `img src` attribute.
4. Use the payload to break out of the attribute context.
5. Verify that the JavaScript alert popup appears.

## Root Cause
User-controlled data from `location.search` is passed to `document.write()` without appropriate handling.

## Security Impact
An attacker may execute JavaScript in a victim's browser.

## Remediation
- Avoid using `document.write()` with untrusted input.
- Use safe DOM APIs such as `textContent`.
- Apply context-aware output encoding.

## Status
Solved
