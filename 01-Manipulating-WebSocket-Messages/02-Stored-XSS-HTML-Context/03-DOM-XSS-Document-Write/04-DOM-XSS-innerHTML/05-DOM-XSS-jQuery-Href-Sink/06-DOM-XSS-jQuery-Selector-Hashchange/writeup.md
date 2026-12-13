# Lab 06: DOM XSS in jQuery Selector Sink Using a Hashchange Event

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
DOM-Based Cross-Site Scripting (DOM XSS)

## Source
`location.hash`

## Sink
jQuery `$()` selector function

## Event
`hashchange`

## Lab Objective
Exploit the DOM XSS vulnerability to trigger the `print()` function in the victim's browser.

## Vulnerable Functionality
Home page auto-scroll feature.

## Practical Steps
1. Inspect the vulnerable JavaScript code using Burp Suite or browser Developer Tools.
2. Open the lab's Exploit Server.
3. Add the iframe payload to the Body section, using the correct lab URL.
4. Store the exploit.
5. Use View exploit to verify that `print()` is triggered.
6. Deliver the exploit to the lab's simulated victim.

## Root Cause
The application uses untrusted URL hash data in a jQuery selector without safely validating or handling it.

## Security Impact
An attacker may trigger JavaScript execution in a user's browser.

## Remediation
- Avoid passing untrusted input directly to jQuery selectors.
- Validate and safely handle URL hash values.
- Use safe DOM APIs.
- Avoid unsafe HTML insertion.

## Status
Solved
