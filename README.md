# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

The challenge is to build out this QR code component and get it as close to the
design as possible. It is a static component with no interactive behaviour, so the
whole thing is one HTML file.

### Screenshot

![Preview of the QR code component](./preview.jpg)

### Links

- Solution URL: [github.com/dungnm02/qr-code-component](https://github.com/dungnm02/qr-code-component)
- Live Site URL: [dungnm02.github.io/qr-code-component](https://dungnm02.github.io/qr-code-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Flexbox
- Styles inlined in a `<style>` block — at this size a separate stylesheet would
  have been more files than the component needs
- [Outfit](https://fonts.google.com/specimen/Outfit) via Google Fonts
- No JavaScript and no media queries: the card is a fixed 288px content width that
  is already centred at every viewport size

### Continued development

Two things I would carry forward rather than repeat:

- Colours are hardcoded hex values (`#d5e1ef`, `#1f314f`, `#68778d`) instead of
  custom properties pulled from the style guide. Fine at this size, a liability the
  moment a second component shares the palette.
- `position: absolute; bottom: 10px` on the attribution takes it out of flow, so it
  can overlap the card on a short viewport. A flex column on `body` with a gap would
  behave properly.

## Author

- GitHub - [@dungnm02](https://github.com/dungnm02)
