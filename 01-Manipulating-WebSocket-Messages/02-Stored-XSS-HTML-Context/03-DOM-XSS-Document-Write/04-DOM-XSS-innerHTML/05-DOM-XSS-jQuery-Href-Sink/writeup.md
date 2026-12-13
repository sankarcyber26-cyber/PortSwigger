# Lab 05: DOM XSS in jQuery Anchor href Attribute Sink

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
DOM-Based Cross-Site Scripting (DOM XSS)

## Source
`location.search` — `returnPath` parameter

## Sink
jQuery attribute manipulation — anchor `href`

## Lab Objective
Understand how user-controlled URL parameters can modify a back link and introduce a DOM XSS vulnerability.

## Vulnerable Functionality
Submit feedback page — Back link.

## Practical Steps
1. Open the Submit feedback page.
2. Modify the `returnPath` query parameter with a test value.
3. Inspect the Back link using browser Developer Tools.
4. Observe how the supplied value is inserted into the anchor's `href` attribute.
5. Verify the unsafe URL handling in the authorized lab.

## Root Cause
The application uses user-controlled URL data to set an anchor's `href` without validating the URL scheme.

## Security Impact
An attacker may cause JavaScript execution when a user interacts with the affected link.

## Remediation
- Validate allowed URL schemes.
- Reject unsafe schemes such as `javascript:`.
- Use trusted, allowlisted return URLs.
- Avoid directly assigning untrusted input to navigation attributes.

## Evidence
Screenshots will be added to this lab folder.

## Status
Solved
