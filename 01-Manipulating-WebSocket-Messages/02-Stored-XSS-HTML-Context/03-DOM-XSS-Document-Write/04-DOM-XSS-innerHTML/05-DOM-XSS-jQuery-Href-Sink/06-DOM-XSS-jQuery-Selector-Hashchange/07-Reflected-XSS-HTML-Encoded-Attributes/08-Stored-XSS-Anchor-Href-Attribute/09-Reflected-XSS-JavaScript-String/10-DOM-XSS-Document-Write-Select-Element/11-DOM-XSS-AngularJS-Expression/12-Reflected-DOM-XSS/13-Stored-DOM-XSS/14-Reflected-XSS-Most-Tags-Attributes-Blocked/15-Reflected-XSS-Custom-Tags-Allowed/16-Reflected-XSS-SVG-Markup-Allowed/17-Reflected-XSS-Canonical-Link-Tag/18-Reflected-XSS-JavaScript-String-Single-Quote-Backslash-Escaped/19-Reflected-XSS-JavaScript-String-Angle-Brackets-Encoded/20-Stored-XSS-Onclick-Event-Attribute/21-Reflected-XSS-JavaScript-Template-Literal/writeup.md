# Lab 21: Reflected XSS into a Template Literal with Angle Brackets, Single and Double Quotes, Backslash and Backticks Unicode-Escaped

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab contains a reflected XSS vulnerability in the search functionality.

The user-controlled search input is reflected inside a JavaScript template literal. Angle brackets, single quotes, and double quotes are HTML-encoded, while backticks are escaped.

The objective was to execute JavaScript inside the template literal and trigger the `alert()` function.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Entered a random alphanumeric string in the search box.
2. Used Burp Suite to intercept the search request.
3. Sent the request to Burp Repeater.
4. Observed that the search input was reflected inside a JavaScript template literal.
5. Identified the encoding and escaping applied to special characters.
6. Tested the template literal injection technique.
7. Used JavaScript template interpolation syntax to execute the alert function.
8. Verified the result by copying the generated URL and opening it in the browser.
9. Successfully triggered the `alert()` function and solved the lab.

## Payload

```javascript
${alert(1)}
