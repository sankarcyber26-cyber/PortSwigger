# Lab 15: Reflected XSS into HTML Context with All Tags Blocked Except Custom Ones

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab blocks all standard HTML tags except custom HTML tags.

The objective was to perform a reflected XSS attack by injecting a custom HTML tag and triggering JavaScript automatically.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Opened the PortSwigger Exploit Server.
2. Prepared an exploit that redirects the victim to the vulnerable search functionality.
3. Injected a custom HTML tag named `xss`.
4. Added an `id` attribute to identify the custom element.
5. Used the `onfocus` event handler to trigger JavaScript when the element receives focus.
6. Added the `tabindex` attribute to make the custom element focusable.
7. Used a URL fragment to automatically focus the injected element when the page loaded.
8. Stored the exploit on the Exploit Server.
9. Delivered the exploit to the victim.
10. Successfully solved the lab.

## Key Concepts

- Reflected XSS
- Custom HTML Elements
- Event Handlers
- Automatic Element Focus
- URL Fragment
- WAF Bypass

## Root Cause

The application reflected user-controlled search input into the HTML response without safely handling custom HTML elements and event-handler attributes.

Although standard HTML tags were blocked, custom tags and certain event handlers were still allowed.

## Remediation

- Apply context-aware output encoding.
- Sanitize untrusted HTML using a trusted HTML sanitizer.
- Prevent untrusted input from creating executable event-handler attributes.
- Avoid inserting user-controlled input directly into HTML.
- Use Content Security Policy (CSP) as an additional security layer.

## Learning Outcome

- Understood how custom HTML tags can be used in XSS testing.
- Learned how the `onfocus` event handler works.
- Understood the role of `tabindex` in making elements focusable.
- Learned how URL fragments can target elements automatically.
- Understood why blocking standard HTML tags alone is not sufficient to prevent XSS.

## References

- PortSwigger Web Security Academy
