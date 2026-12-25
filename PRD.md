# PRD: Digital Flower Gift

**Status:** Draft, first version built
**Date:** 25 December 2026
**Page:** `index.html`
**References:** [diamondart.dev reel](https://www.instagram.com/reel/DhCXpo8tAAj/) for the word-art style; a florist photo of pink lilies in white paper for the flower and paper shapes

## 1. Summary

A full-screen web page that gives someone a bouquet that never wilts. The bouquet is a live 3D scene drawn entirely with small coloured words: the roses are made of "rose", the wrapping of "paper". The sender adds a name and a message, then shares the gift as a link.

## 2. Goal

Let anyone send a personal, surprising gift in under a minute, with no app, account or payment.

The gift works if the recipient:

- sees a bouquet first, then discovers it is made of words;
- finds their own name in the message and in the ribbon;
- can open it on the phone where they received the link.

## 3. Users

| User | Needs |
|---|---|
| Sender | Write a name and message, preview the gift, copy a link |
| Recipient | Open the link, watch the bouquet appear, read the message, explore |

## 4. Requirements

### Bouquet

| ID | Requirement | Priority |
|---|---|---|
| B1 | Full-screen bouquet on a near-black background, with no code panel | Must |
| B2 | Pink lilies with strongly curved, ruffled petals, green and pink lily buds, pink and cream roses, leaves, layered white wrapping paper with a wavy edge, and a rose-pink ribbon | Must |
| B3 | Everything in the scene is drawn with words that match its material | Must |
| B4 | On opening, a blue butterfly circles as the paper, roses and lilies appear in turn | Must |
| B8 | A maroon card on a gold pick shows the recipient's name and keeps facing the viewer as the bouquet turns. Names with a word over 8 letters, or more than 3 words, show an initial. No shop logo | Must |
| B7 | The bouquet looks full from every side, with no dark gaps between the flowers | Must |
| B5 | The butterfly keeps flying and regularly rests on the flowers | Should |
| B6 | The ribbon is written with the recipient's name, or "for you" if there is none | Should |

Words used: `lily bloom`, `bud`, `rose`, `leaf`, `paper`, `pollen`, `morpho fly`, `with love` (the gold pick), `love` (the hearts), and the recipient's name.

### Card

| ID | Requirement | Priority |
|---|---|---|
| C1 | Show the recipient's name, the message and an optional sender name | Must |
| C2 | Reveal the card after the bouquet has formed | Must |
| C3 | Form limits: names 40 characters, message 240 characters | Must |
| C4 | "Copy gift link" produces a link that opens the same card | Must |
| C5 | "See the bouquet" previews the gift and replays the opening | Must |
| C6 | A recipient can choose "Send flowers back", with the names already swapped | Could |

### PIN

| ID | Requirement | Priority |
|---|---|---|
| P1 | The main link asks for a fixed 8-digit PIN before showing the bouquet, name or note | Must |
| P5 | The right PIN shows a beating heart that bursts into small hearts, then the bouquet grows. A wrong PIN shows a heart that cracks, falls apart and fades, and the PIN can be retyped straight away | Must |
| P6 | With reduced motion, both hearts appear without movement | Should |
| P2 | The built-in card is stored encrypted; the PIN and note never appear in the source | Must |
| P3 | The PIN is asked again on every visit | Must |
| P4 | Gift links made with "Write a card" open without a PIN, because their card is in the link | Must |

The PIN keeps casual visitors out. An 8-digit PIN can still be guessed by someone determined who has the file, so the note should not hold anything sensitive.

### Interaction

| Action | Touch | Mouse | Keyboard |
|---|---|---|---|
| Turn the bouquet | Drag | Drag | Arrow keys |
| Zoom | Pinch or double-tap | Scroll or double-click | `+` and `-` |
| Zoom with a button | "Look closer" | "Look closer" | Tab, then Enter |

- The bouquet turns slowly when nobody is touching it.
- The letters grow with zoom until the words are readable.
- The card hides while zoomed in, so it never covers the flowers.

## 5. Quality requirements

- **Devices:** current Chrome, Safari, Edge and Firefox, on phone and desktop. WebGL2 is required; without it the card still shows, with a short explanation.
- **Performance:** target 60 frames per second on a recent laptop and at least 30 on a mid-range phone.
- **Accessibility:** keyboard control, visible focus and a text description of the scene. With reduced motion enabled, the finished bouquet shows immediately and does not turn by itself.
- **Privacy:** no account, tracking or database. The card is stored after the `#` in the link, which browsers do not send to the web server. Anyone who has the link can read the card.
- **Delivery:** one HTML file with no external libraries, fonts or images.

## 6. Out of scope

- The typing code panel from the reel
- Music or sound
- Choosing different flowers or colours
- Accounts, saved gifts, scheduled sending and payment
- Exporting the bouquet as a video or image
- RKP or Dinsos event branding

## 7. Acceptance checks

1. Opening the page without a card in the link shows only the PIN screen. The right PIN opens the built-in card and bouquet; a wrong PIN shows a clear message and reveals nothing.
2. A link with a name, message and sender shows all three correctly, including accents and emoji.
3. The recipient's name or initial is readable on the maroon card, from every side, without zooming.
4. "Look closer" makes the words readable; "Step back" brings the card back.
5. The bouquet and card do not overlap at 375 × 812 or 1440 × 900.
6. Text typed into the card is always shown as text and never runs as code.

## 8. Before launch

- **Hosting:** the page needs a public web address before gift links work for other people.
- **Phone testing:** confirm the frame rate on a real mid-range Android phone and an iPhone.
- **Open question:** should the interface and default message be in Indonesian, English or both?
