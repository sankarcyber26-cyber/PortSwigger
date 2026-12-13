# Lab 04: DOM XSS in innerHTML Sink Using location.search

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
DOM-Based Cross-Site Scripting (DOM XSS)

## Source
`location.search`

## Sink
`innerHTML`

## Lab Objective
Exploit the DOM-based XSS vulnerability to execute JavaScript through the search functionality.

## Payload Used
```html
<img src=1 onerror=alert(1)>
```

## Practical Steps
1. Enter the XSS payload in the search box.
2. Click Search.
3. The invalid image source triggers the `onerror` event.
4. The event handler executes `alert(1)`.

## Root Cause
The application uses user-controlled data from `location.search` in an `innerHTML` assignment without appropriate sanitization.

## Security Impact
An attacker may execute JavaScript in a victim's browser.

## Remediation
- Avoid assigning untrusted input to `innerHTML`.
- Use `textContent` when inserting plain text.
- Sanitize HTML when HTML input is required.

## Status
Solved
