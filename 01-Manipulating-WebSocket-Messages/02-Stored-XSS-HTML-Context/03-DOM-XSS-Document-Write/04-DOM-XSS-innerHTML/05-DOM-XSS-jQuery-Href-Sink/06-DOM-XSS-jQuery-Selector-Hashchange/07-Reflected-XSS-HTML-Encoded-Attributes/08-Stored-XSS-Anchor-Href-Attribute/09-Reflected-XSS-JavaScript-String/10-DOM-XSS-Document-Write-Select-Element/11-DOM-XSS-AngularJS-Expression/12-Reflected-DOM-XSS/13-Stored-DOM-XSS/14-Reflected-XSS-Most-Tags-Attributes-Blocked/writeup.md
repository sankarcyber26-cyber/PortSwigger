# Lab 14: Reflected XSS into HTML Context with Most Tags and Attributes Blocked

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab contains a reflected XSS vulnerability in the search functionality. A Web Application Firewall (WAF) blocks most common XSS tags and attributes.

The objective is to bypass the WAF and execute the JavaScript `print()` function without requiring user interaction.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Tested a standard XSS payload:
   `<img src=1 onerror=print()>`

2. Observed that the WAF blocked the payload.

3. Opened the lab using Burp Suite's browser.

4. Captured the search request and sent it to Burp Intruder.

5. Replaced the search parameter with `<>` and configured a payload position.

6. Used the PortSwigger XSS Cheat Sheet to test different HTML tags.

7. Reviewed the Intruder results and identified that the `body` tag was accepted with a `200` response.

8. Tested different event handlers using Burp Intruder.

9. Identified that the `onresize` event handler was accepted.

10. Prepared an iframe-based exploit using the allowed `body` tag and `onresize` event handler.

11. Stored the exploit on the Exploit Server.

12. Delivered the exploit to the victim.

13. Successfully triggered the `print()` function without requiring user interaction.

## Final Payload

The lab solution used an iframe containing the following HTML:

`<iframe src="https://YOUR-LAB-ID.web-security-academy.net/?search=%22%3E%3Cbody%20onresize=print()%3E" onload=this.style.width='100px'>`

## Tools Used

- Burp Suite
- Burp Intruder
- PortSwigger XSS Cheat Sheet
- PortSwigger Exploit Server

## Root Cause

The application reflected user-controlled search input into an HTML context without sufficient protection against executable HTML elements and event-handler injection.

## Remediation

- Implement context-aware output encoding.
- Sanitize untrusted HTML using a trusted HTML sanitizer.
- Avoid inserting untrusted input directly into HTML.
- Do not rely only on a Web Application Firewall for XSS protection.
- Implement Content Security Policy (CSP) as an additional security layer.

## Key Learning

- Learned how to test WAF filtering behavior using Burp Intruder.
- Understood how to identify allowed HTML tags and event handlers.
- Learned how an iframe can be used in an authorized XSS lab exploit.
- Understood why WAF filtering alone is not sufficient to prevent XSS.

## References

- PortSwigger Web Security Academy
- PortSwigger XSS Cheat Sheet
