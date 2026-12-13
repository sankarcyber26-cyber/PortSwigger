# Lab 11: DOM XSS in AngularJS Expression with Angle Brackets and Double Quotes HTML-Encoded

## Platform
PortSwigger Web Security Academy

## Difficulty
Practitioner

## Vulnerability
DOM-Based Cross-Site Scripting (DOM XSS)

## Technology
AngularJS

## Injection Context
AngularJS Expression

## Lab Objective
Understand how AngularJS expressions can execute JavaScript when user-controlled input is processed inside an AngularJS application.

## Vulnerable Functionality
Search functionality.

## Payload Used
```javascript
{{$on.constructor('alert(1)')()}}
```

## Practical Steps
1. Enter a random alphanumeric string in the search box.
2. Inspect the page source.
3. Observe that the search input is enclosed within an `ng-app` directive.
4. Enter the AngularJS expression in the search box.
5. Click Search.
6. Verify that the alert popup appears.

## Root Cause
The application processes untrusted user input as an AngularJS expression inside an AngularJS application.

## Security Impact
An attacker may execute JavaScript in a victim's browser.

## Remediation
- Avoid evaluating untrusted user input as AngularJS expressions.
- Keep AngularJS templates separate from user-controlled content.
- Use safe data-binding practices.
- Apply appropriate input handling and output encoding.

## Status
Solved
