# Lab 07: Reflected XSS into Attribute with Angle Brackets HTML-Encoded

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
Reflected Cross-Site Scripting (Reflected XSS)

## Injection Context
HTML Attribute Context

## Lab Objective
Understand how reflected input can break out of a quoted HTML attribute and trigger JavaScript execution.

## Vulnerable Functionality
Blog search functionality.

## Payload Used
```html
"onmouseover="alert(1)
```

## Practical Steps
1. Submit a random alphanumeric string in the search box.
2. Inspect the search request using Burp Suite.
3. Observe that the input is reflected inside a quoted HTML attribute.
4. Test the attribute context using the supplied payload.
5. Open the resulting URL and move the mouse over the affected element.
6. Verify the alert popup.

## Root Cause
The application reflects user-controlled input inside a quoted HTML attribute without safely encoding the attribute context.

## Security Impact
An attacker may execute JavaScript in a victim's browser.

## Remediation
- Apply context-aware output encoding.
- Safely handle untrusted data in HTML attributes.
- Avoid unsafe HTML construction.

## Status
Solved
