# Lab 16: Reflected XSS with Some SVG Markup Allowed

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab contains a reflected XSS vulnerability in the search functionality.

The application blocks common HTML tags but allows certain SVG elements and event handlers.

The objective was to bypass the filtering and execute the JavaScript `alert()` function.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Tested a common XSS payload:
   `<img src=1 onerror=alert(1)>`

2. Observed that the application blocked the payload.

3. Opened the lab using Burp Suite's browser.

4. Captured the search request and sent it to Burp Intruder.

5. Replaced the search parameter value with `<>` and configured a payload position.

6. Used the PortSwigger XSS Cheat Sheet to test different HTML tags.

7. Reviewed the Intruder results and identified the allowed SVG-related tags:
   - `svg`
   - `animatetransform`
   - `title`
   - `image`

8. Tested different event-handler attributes using Burp Intruder.

9. Identified that the `onbegin` event handler was accepted with a `200` response.

10. Combined the allowed SVG markup and event handler to construct the XSS vector.

11. Visited the crafted URL in the browser.

12. Successfully triggered the `alert()` function and solved the lab.

## Key Findings

- Common HTML tags were blocked.
- Some SVG elements were allowed.
- The `onbegin` event handler was not properly filtered.
- Burp Intruder helped identify the allowed tags and attributes.

## Tools Used

- Burp Suite
- Burp Intruder
- PortSwigger XSS Cheat Sheet
- Firefox Browser

## Root Cause

The application relied on incomplete filtering of HTML tags and attributes.

Although common HTML elements were blocked, certain SVG elements and event handlers remained available, allowing an attacker to inject executable content.

## Remediation

- Use a trusted HTML sanitization library.
- Apply context-aware output encoding.
- Properly validate and sanitize SVG content.
- Remove unsafe event-handler attributes from user-controlled HTML.
- Implement Content Security Policy (CSP) as an additional security layer.
- Do not rely only on blacklist-based filtering.

## Learning Outcome

- Learned how to test HTML tag filtering using Burp Intruder.
- Understood how SVG elements can introduce XSS risks.
- Learned how event handlers can be tested independently.
- Understood why incomplete tag and attribute filtering can lead to XSS vulnerabilities.

## References

- PortSwigger Web Security Academy
- PortSwigger XSS Cheat Sheet
