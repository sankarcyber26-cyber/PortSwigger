# Lab 13: Stored DOM XSS

## Platform
PortSwigger Web Security Academy

## Difficulty
Practitioner

## Vulnerability
Stored DOM-Based Cross-Site Scripting (Stored DOM XSS)

## Lab Objective
Understand how stored blog comments can trigger DOM-based XSS due to improper client-side input handling.

## Vulnerable Functionality
Blog comment functionality.

## Payload Used
```html
<><img src=1 onerror=alert(1)>
```

## Practical Steps
1. Open the vulnerable blog post.
2. Submit a comment containing the lab payload.
3. Observe how the application processes angle brackets.
4. Understand how the incomplete replacement filter can be bypassed.
5. Verify that the alert popup appears when the stored comment is rendered.

## Root Cause
The application uses JavaScript `replace()` with a string argument to encode angle brackets. This replaces only the first occurrence, leaving subsequent occurrences unencoded.

## Security Impact
An attacker may execute JavaScript in the browser of users viewing the affected blog post.

## Remediation
- Use a trusted HTML sanitization library.
- Do not rely on single-occurrence string replacement for security filtering.
- Use safe DOM APIs such as `textContent`.
- Apply appropriate output encoding.

## Key Learning
JavaScript `replace()` with a string argument replaces only the first matching occurrence. Incomplete filtering can lead to Stored DOM XSS.

## Status
Solved
