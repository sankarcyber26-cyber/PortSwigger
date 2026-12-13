# Lab 09: Reflected XSS into a JavaScript String with Angle Brackets HTML Encoded

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
Reflected Cross-Site Scripting (Reflected XSS)

## Injection Context
JavaScript String Context

## Lab Objective
Understand how reflected input inside a JavaScript string can be exploited by breaking out of the string context.

## Vulnerable Functionality
Search query tracking.

## Payload Used
```javascript
'-alert(1)-'
```

## Practical Steps
1. Submit a random alphanumeric string in the search box.
2. Inspect the search request using Burp Suite.
3. Observe that the input is reflected inside a JavaScript string.
4. Replace the input with the lab payload.
5. Open the resulting URL in the browser.
6. Verify that the alert popup appears.

## Root Cause
The application reflects user-controlled input inside a JavaScript string without correctly encoding it for the JavaScript context.

## Security Impact
An attacker may execute JavaScript in a victim's browser.

## Remediation
- Apply context-aware JavaScript output encoding.
- Avoid inserting untrusted input directly into JavaScript strings.
- Prefer safe data handling methods.

## Status
Solved
