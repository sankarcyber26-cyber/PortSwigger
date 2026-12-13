# Lab 08: Stored XSS into Anchor href Attribute with Double Quotes HTML-Encoded

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
Stored Cross-Site Scripting (Stored XSS)

## Injection Context
HTML Anchor `href` Attribute

## Lab Objective
Understand how a stored comment can introduce an unsafe JavaScript URL into an anchor attribute.

## Vulnerable Functionality
Blog comment functionality — author website link.

## Payload Used
```javascript
javascript:alert(1)
```

## Practical Steps
1. Post a comment with a random alphanumeric string in the Website field.
2. Inspect the comment submission request using Burp Suite.
3. View the blog post and inspect the rendered author link.
4. Observe how the Website value is reflected in the anchor `href` attribute.
5. Test the URL handling with the lab payload.
6. Verify the alert when clicking the comment author's name.

## Root Cause
The application stores and renders an untrusted URL in an anchor `href` attribute without validating its scheme.

## Security Impact
An attacker may execute JavaScript when a user interacts with the affected link.

## Remediation
- Allow only trusted URL schemes such as `https`.
- Validate and sanitize user-supplied URLs.
- Reject dangerous schemes such as `javascript:`.
- Apply context-aware output encoding.

## Status
Solved
