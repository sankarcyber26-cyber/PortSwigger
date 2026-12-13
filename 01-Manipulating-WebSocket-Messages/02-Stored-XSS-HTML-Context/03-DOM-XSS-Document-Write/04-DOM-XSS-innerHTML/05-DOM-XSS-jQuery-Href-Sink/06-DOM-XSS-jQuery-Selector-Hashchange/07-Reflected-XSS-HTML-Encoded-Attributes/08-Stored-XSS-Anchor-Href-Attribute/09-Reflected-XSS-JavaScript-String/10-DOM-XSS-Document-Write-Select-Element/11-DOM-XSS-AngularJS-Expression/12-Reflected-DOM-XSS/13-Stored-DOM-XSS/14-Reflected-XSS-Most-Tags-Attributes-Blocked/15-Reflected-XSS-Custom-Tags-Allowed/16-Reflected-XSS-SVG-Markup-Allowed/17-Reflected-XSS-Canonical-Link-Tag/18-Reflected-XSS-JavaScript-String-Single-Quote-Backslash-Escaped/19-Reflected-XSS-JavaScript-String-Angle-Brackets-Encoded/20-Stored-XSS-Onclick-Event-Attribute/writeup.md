# Lab 20: Stored XSS into Onclick Event with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes and Backslash Escaped

## Difficulty
Practitioner

## Status
Solved

## Lab Description
This lab contains a stored XSS vulnerability in the blog comment functionality.

User-controlled input from the Website field is reflected inside an `onclick` event-handler attribute.

The objective was to submit a comment that executes the JavaScript `alert()` function when the comment author's name is clicked.

## Vulnerability
Stored Cross-Site Scripting (XSS)

## Steps Performed

1. Opened the PortSwigger lab.
2. Submitted a comment with a random alphanumeric value in the Website field.
3. Used Burp Suite to intercept the comment submission request.
4. Sent the request to Burp Repeater.
5. Viewed the published comment and intercepted the corresponding request.
6. Sent the second request to another Burp Repeater tab.
7. Observed that the Website input was reflected inside an `onclick` event-handler attribute.
8. Identified that angle brackets and double quotes were HTML-encoded, while single quotes and backslashes were escaped.
9. Modified the Website input using the following lab payload:

   `http://foo?&apos;-alert(1)-&apos;`

10. Submitted the comment.
11. Opened the published comment and clicked the author's name.
12. Successfully triggered the `alert()` function and solved the lab.

## Payload

```text
http://foo?&apos;-alert(1)-&apos;
