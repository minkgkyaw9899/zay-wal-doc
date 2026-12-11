# ZayWal: Design System

Version: 0.1 (draft) | Audience: iOS, Android | Source of truth for the shared look. Tokens: `tokens.json` in this folder.

The feel: **calm, clean, obvious.** A first-time user should record an expense without instructions. Plenty of space, one primary action per screen, quiet colour, big friendly titles.

Each platform builds this with its own native components (iOS: SwiftUI and Liquid Glass, Android: Jetpack Compose and Material 3). The look matches, the controls feel native. Platform engineering rules stay in each platform repo. If this file and a platform file disagree on **look**, this file wins. On platform engineering, the platform file wins.

## 1. Principles
1. One primary action per screen. Everything else is secondary.
2. Colour is never the only signal. Always pair it with an icon and words.
3. Content is flat and quiet. Only the control layer (bars, buttons, sheets) may use glass or elevation.
4. Plain words, no accounting jargon.
5. Everything scales: text follows the system font size up to the largest accessibility size, nothing has a fixed height, Burmese gets extra line room and is never clipped.
6. Light and Dark are both first class. Languages: English and Burmese now, Vietnamese later.
7. Ledger, not wallet: never imply in-app payment or a wallet balance.

## 2. Tokens
See `tokens.json` for every value. Summary:
- **Colour (11):** primary, onPrimary, background, surface, surfaceRaised, textPrimary, textSecondary, divider, within, over, caution. Use token names only, never raw hex in screens.
- **Space:** 4, 8, 12, 16, 24, 32. **Radius:** field 14, card 20.
- **Type:** rounded sans for display, title and headline, system sans for body. Use the platform's text styles so Dynamic Type or font scale works.
- **Motion:** step 350 ms smooth, quick 150 ms ease-out. Reduce Motion means fade only.

## 3. Components
| Component | Look and behaviour |
|---|---|
| **BrandMark** | Rounded tile in `primary` with three horizontal bars in `onPrimary` (widths 50%, 34%, 42% of the tile, left aligned). Tile size scales with text size (about 52). Drawn in code, no image. Decorative, hidden from screen readers. |
| **AuthBackdrop** | A very soft elliptical glow of `primary` at 16% opacity fading to 0, anchored top centre, behind content only. Decorative. |
| **AuthHeader** | Title (title style, `textPrimary`, marked as heading) and optional subtitle (body, `textSecondary`), left aligned, 8 apart. |
| **StepIndicator** | A row of thin capsules (4 high, 4 apart), one per step. Done and current use `primary`, upcoming use `divider`. Announces "Step N of M". |
| **Field (text and password)** | Label above in subhead `textSecondary`, input below on `surface`, radius 14, min height 44, 16 side padding. 1 hairline `divider` border, becoming a 2 `primary` border on focus (150 ms). Password has a show/hide toggle with a 44 target. The label is also the accessible name. |
| **OTP field** | 6 boxes on `surface`, radius 14, min height 56, 8 apart, digits in tabular title style. Active box has the 2 `primary` border. One hidden real input drives them so SMS and email autofill and paste work. At accessibility font sizes the boxes wrap to 2 rows of 3. |
| **Primary button** | Full width, large, `primary` fill, `onPrimary` label, min height 44. Shows a spinner in place of the label while loading. One per screen. |
| **Secondary button** | Full width, large, quiet tonal or glass style, same height. |
| **Status banner** | `surface` card, radius 14, icon plus words. Error: triangle icon in `over`. Success: check icon in `within`. Text stays `textPrimary`. Announced to screen readers when it appears, prefixed with "Error" or "Success". |
| **Value row** | Icon in `primary` on a 12% `primary` rounded square, then one line of `textPrimary` text. |

## 4. Screen anatomy (auth, phase 1)
- **Welcome:** BrandMark and "ZayWal" wordmark with a **language dropdown** (globe icon and the language name in its own script) at the trailing end, display title "Shared household costs, made clear.", three value rows. Bottom pinned: **Create account** (primary), **Log in** (secondary). Content scrolls above the pinned buttons.
- **Login:** header ("Welcome back"), optional success banner, Email, Password, error banner, **Log in**, text button "Forgot password?".
- **Register (3 steps):** StepIndicator, then Email, Code, Details (name, password). There is no language field here: the chosen app language is saved to the profile. The step content slides in from the trailing edge. A success haptic fires when the code is verified.
- **Forgot password (3 steps):** Email, Code, New password. Finishing returns to Login with a success banner.
- **Code step:** header with the email, OTP field, countdown "Code expires in 1:59" (locale digits, updates every second, not re-announced each tick), resend text button disabled for 60 s, "Use a different email". When expired: "Code expired" in `over` and **Send a new code** becomes the primary button. After expiry, hide any old wrong-code error.
- **Signed in (placeholder):** circular avatar with the first letter, name, "You are signed in.", Log out.

## 5. Behaviour that is part of the design
- **Language** is chosen only on the Welcome screen (English or Burmese). It switches the whole app at once and is remembered. First launch follows the phone if it is Burmese, otherwise English. It is a display preference, so plain local storage is fine.
- Return or Go on the email field sends the code. Scrolling dismisses the keyboard.
- Errors say what happened and what to do. Never blame the user.
- The server owns the 2 minute OTP expiry and 60 s resend time. Clients show a countdown from the server's numbers and never hardcode them.
- Haptics only for confirmations, sparingly.
- Touch targets at least 44 x 44.

## 6. Copy (English and Burmese)
Strings live in each platform's resource file. Keys and Burmese text for the screens above are in the iOS String Catalog today. Burmese text needs a native speaker's review before release. Use Myanmar Unicode, never Zawgyi.

## 7. Platform mapping
| Idea | iOS | Android (suggested) |
|---|---|---|
| Colour tokens | Asset catalog colour sets, `Token` enum | Compose `ColorScheme` custom roles, light and dark |
| Spacing, radius, type, motion | `Space`, `Radius`, `Typeface`, `Motion` enums | Theme objects with the same names |
| Control layer | Liquid Glass buttons and bars | Material 3 filled and tonal buttons, top app bar |
| Rounded type | SF Rounded | A rounded sans such as Nunito (a font dependency, needs approval) |
| Reduce motion | Environment flag | The system animation scale or accessibility setting |

## Change log
- **0.2:** Language dropdown moved to the Welcome screen only. Removed from the register details step.
- **0.1:** First shared design system, extracted from the iOS auth screens.
