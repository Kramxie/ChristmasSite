---
name: romantic-letter-website
description: Builds a mobile-first romantic gift website with an animated flower intro, a sealed envelope, and a letter that opens on tap. Use this whenever the user wants a surprise website, digital love letter, or greeting page for Christmas, an anniversary, a birthday, or Valentine's, especially if they have a Python animation to bring to the web.
---

# Romantic Letter Website

Build a small gift website that feels personal and works well on a phone.

## Gather first

Ask only for what is missing. If the user wants to start right away, use clear placeholders.

- Recipient's name and sender's name
- Occasion
- The letter message
- Flower animation source code (optional)
- Music file (optional)

Use the letter exactly as written. Do not rewrite or add to it unless asked.

## Experience flow

1. **Flower intro.** Flowers grow and bloom on screen. Include a small "Skip" button.
2. **Sealed envelope.** Fade to a closed envelope with a red wax seal and "For [name], tap to open".
3. **Opening.** On tap, the seal breaks, the flap opens, and the letter slides out and enlarges.
4. **Reading.** The message appears with a gentle typewriter effect. A tap shows the full text at once.

## Build rules

- Use plain HTML, CSS, and JavaScript in one `index.html`. No frameworks or build step.
- Keep names, message, and file names in a `CONFIG` object at the top of the script so they are easy to edit.
- Design for a narrow phone screen first, then check larger screens. Use `100dvh` for full-screen sections.
- Make the envelope a real `<button>` and ignore repeat taps while it is opening.
- Animate with `transform` and `opacity`. Open the flap with `rotateX` from its top edge, and move it behind the letter once open.
- Let a long letter scroll inside the paper. Use `textContent` and `white-space: pre-line` to keep line breaks safe.
- Start music inside the tap handler, since phones usually block autoplay. If playback fails, continue silently.
- Respect `prefers-reduced-motion` by showing the finished flowers and letter with minimal movement.

## Converting a Python animation

Browsers do not run Python on their own, so rewrite the animation in JavaScript using canvas or SVG.

- Read the code first and identify the shapes, colors, drawing order, and timing.
- For `turtle`: the origin is the center and y points up, while canvas starts top-left with y pointing down. Flip y and reverse angle direction.
- Draw over time with `requestAnimationFrame`.
- Scale the drawing to fit the screen and account for `devicePixelRatio` so it stays sharp.
- If the code came from someone else, remind the user to check that reuse is allowed and to credit the author.

With no source code, create an original bloom animation.

## Style

Soft, warm colors, readable text (at least 16px), and one handwritten-style font for headings with a fallback. For Christmas, add light falling snow. Keep effects gentle so the letter stays the focus.

## Before delivering

- [ ] Intro moves to the envelope, including when skipped
- [ ] Envelope opens once and the full letter is readable
- [ ] Nothing is cut off on a small phone screen
- [ ] The page works with no music file

Say which items you actually tested, and ask the user to try it on a real phone.

## Publishing

Offer simple steps for free hosting such as Netlify or GitHub Pages. File names are case-sensitive online. Warn the user that anyone with the link can view the page, and a public GitHub repository also exposes the letter, so leave out addresses and other private details.