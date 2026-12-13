# Lab 19: Reflected XSS into a JavaScript String with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes Escaped

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab contains a reflected XSS vulnerability in the search query tracking functionality.

The application HTML-encodes angle brackets and double quotes and escapes single quotes. However, the backslash character is not properly escaped.

The objective was to break out of the JavaScript string and execute the `alert()` function.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Entered a random alphanumeric string in the search box.
2. Used Burp Suite to intercept the search request.
3. Sent the request to Burp Repeater.
4. Observed that the search input was reflected inside a JavaScript string.
5. Tested the payload `test'payload`.
6. Observed that the single quote was escaped with a backslash.
7. Tested the payload `test\payload`.
8. Observed that the backslash was not escaped.
9. Identified that the unescaped backslash could be used to bypass the existing JavaScript string protection.
10. Used the following payload to break out of the JavaScript string:

    `\'-alert(1)//`

11. Copied the resulting URL and opened it in the browser.
12. Successfully triggered the `alert()` function and solved the lab.

## Payload

```javascript
\'-alert(1)//
