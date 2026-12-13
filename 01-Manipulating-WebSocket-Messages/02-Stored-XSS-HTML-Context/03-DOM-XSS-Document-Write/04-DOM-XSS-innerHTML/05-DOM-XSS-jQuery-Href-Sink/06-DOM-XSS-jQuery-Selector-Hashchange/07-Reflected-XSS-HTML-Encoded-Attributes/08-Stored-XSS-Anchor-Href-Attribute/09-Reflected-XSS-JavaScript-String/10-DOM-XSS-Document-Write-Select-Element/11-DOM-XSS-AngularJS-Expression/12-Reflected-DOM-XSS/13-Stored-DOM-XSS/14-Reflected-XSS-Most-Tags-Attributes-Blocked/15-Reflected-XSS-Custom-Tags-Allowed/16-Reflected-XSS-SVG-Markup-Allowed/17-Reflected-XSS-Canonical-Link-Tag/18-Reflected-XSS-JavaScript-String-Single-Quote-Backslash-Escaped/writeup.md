# Lab 18: Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab contains a reflected XSS vulnerability in the search query tracking functionality.

The user-controlled search input is reflected inside a JavaScript string. Single quotes and backslashes are escaped, making it difficult to break out of the JavaScript string.

The objective was to break out of the JavaScript context and execute the `alert()` function.

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Steps Performed

1. Entered a random alphanumeric string in the search box.
2. Used Burp Suite to intercept the search request.
3. Sent the request to Burp Repeater.
4. Observed that the search input was reflected inside a JavaScript string.
5. Tested the payload `test'payload`.
6. Observed that the single quote was escaped with a backslash.
7. Identified that escaping single quotes alone did not prevent breaking out of the JavaScript context.
8. Used a closing script tag followed by a new script block to escape the existing script context.
9. Tested the payload in the browser.
10. Successfully triggered the `alert()` function and solved the lab.

## Payload

```html
</script><script>alert(1)</script>
