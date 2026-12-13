# Lab 01: Manipulating WebSocket Messages to Exploit Vulnerabilities

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
WebSocket Message Manipulation / Cross-Site Scripting (XSS)

## Lab Objective
Understand how modifying WebSocket messages can bypass client-side HTML encoding and trigger an XSS payload.

## Key Concepts
- WebSockets
- WebSocket History in Burp Suite
- Client-side HTML encoding
- Message interception and modification
- Cross-Site Scripting (XSS)

## Practical Workflow
1. Open the lab and navigate to Live Chat.
2. Send a normal chat message.
3. Inspect the WebSocket message in Burp Suite.
4. Compare how normal characters and special characters are transmitted.
5. Study how client-side encoding affects the message.

## Learning Outcome
Learned how WebSocket messages can be inspected and why server-side input handling and output encoding are important for preventing XSS.

## Evidence
Screenshots will be added in the `evidence/` folder.

## Status
In Progress
