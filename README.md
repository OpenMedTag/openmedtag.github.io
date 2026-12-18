# OpenMedTag Relay Page

This is the page a medical tag's QR code opens. OpenMedTag is an open platform for medical tag info: a QR code and PIN are etched into a medical tag, and a responder who scans it can see the wearer's medical details after entering the PIN.

This repository holds only that public page, served at https://openmedtag.github.io/. The page itself stores no medical data. Each tag owner's details live in their own Google account, in a small app they set up themselves, and the page fetches them from there after the PIN is checked.

## How it works

1. The QR code on a tag encodes `https://openmedtag.github.io/#<script ID>`. The part after `#` identifies the owner's app and is never sent to GitHub's servers.
2. The page asks for the PIN and sends it to the owner's app, which checks it, limits wrong guesses and returns the details.
3. A correct PIN gives the responder a link that works for 12 hours, which they can reload or pass on to other clinicians by QR code.

The PIN check, the wrong-guess lockout and the session links all run in the owner's app, not in this page.

## Using this relay page

**Owners and engraving shops are free to use this page as it is**. Point your tags at https://openmedtag.github.io/ and you get updates and long-term maintenance from the project, which has a succession plan so the address stays up.

**If you want to change how it looks or behaves**, you can instead host your own page. Fork this repository and publish it on your own GitHub Pages site or any static web host.

*Tags made for your copy depend on your site staying online, so choose an address you can keep for as long as the tags are in use.*

Either way, the page talks to tag owners' individual apps through a versioned interface, so older apps will continue working with newer copies of the page.

## License

**CDDL-1.1**. If you modify a file, keep its license header and add a note saying you changed it. See [LICENSE.md](./LICENSE.md) for more details.

The bundled QR code library keeps its own MIT license.

## NOT A MEDICAL DEVICE

OpenMedTag is a convenience, **not a substitute for a medical ID or a clinical record**. Tag owners are responsible for keeping their details accurate. The system relies on GitHub and Google services that may change or fail.
