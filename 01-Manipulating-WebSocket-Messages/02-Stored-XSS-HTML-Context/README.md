# Lab 02: Stored XSS into HTML Context with Nothing Encoded

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
Stored Cross-Site Scripting (Stored XSS)

## Lab Objective
Submit a comment containing JavaScript that executes when the blog post is viewed.

## Vulnerable Functionality
Blog comment functionality.

## Payload Used
```html
<script>alert(1)</script>
```

## Practical Steps
1. Open the vulnerable blog post.
2. Enter the XSS payload in the comment box.
3. Enter a name, email, and website.
4. Click Post comment.
5. Return to the blog post and verify the alert popup.

## Root Cause
The application stores and renders user-supplied comment content without properly encoding or sanitizing HTML input.

## Security Impact
An attacker could execute JavaScript in the browser of users viewing the affected blog post.

## Remediation
- Apply context-aware output encoding.
- Sanitize untrusted HTML using a trusted HTML sanitizer when HTML is required.
- Implement a Content Security Policy as an additional security layer.

## Evidence
Screenshots to be added in the `evidence/` folder.

## Status
Solved
