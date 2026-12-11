# Quality checklist

Walk this list before handing over. Each line is a yes or no.

## Visual

- The home is the product shell: sidebar, one question, the ask bar, starters, one line of fine print. No marketing copy on it.
- Every button and chip is a pill; the primary pill is the inverse of the page in both themes.
- Only the overview display line is bold; other headlines are medium weight with tight negative tracking.
- Exactly one word in the overview display line is multicoloured, and nothing else is.
- Cards, plan columns and banners are flat; only floating things cast a shadow.
- Eyebrows and labels are sentence case, never tracked capitals.
- The ideas page sits on its mint canvas, header and footer included, in both themes.

## Images

- Every picture is a gradient field with one white interface piece, a product mock or a user-supplied image in the same rounded frame.
- Neighbouring pictures use different fields.
- Every referenced image file exists; there are no empty frames.

## Motion

- Headlines rise once on entering a view; the thinking dot is the only loop.
- With reduced motion, nothing animates and replies appear at once.

## Completeness and interaction

- The ask bar grows, sends on Enter (not while composing text in an input method), keeps Shift+Enter for a new line, and the send button is disabled when empty.
- Starters, ideas cards and the library all start a request; replies stream, show tools and, where relevant, a card whose primary pill responds.
- Theme toggle, menu, sidebar collapse and drawer, tabs, rails, accordions, plan switch, comparison table, sub-navigation, filters, toggles and both forms work.
- Forms show errors on blur and on submit without moving the button, then a success panel that echoes the name or email.
- Every link reaches a view, a section ID or a real page; no `href="#"`.
- Each view opens correctly from a deep link (`template.html#/pricing`).

## Responsive

- At 1440, 1024 and 768 the header never wraps; below 1060 the links move into the menu.
- Below 860 the sidebar is a drawer with a scrim and closes on Escape.
- At 390 nothing scrolls sideways; rails, the job board and the comparison table scroll inside themselves.
- Plan columns go 4, 2, 1; feature cards 4, 2, 1; ideas 3, 2, 1.

## Accessibility

- One H1 per view; tabs, switches and toggles expose `aria-selected` or `aria-pressed`; accordions expose `aria-expanded`.
- Focus is visible on every control; the skip link reaches the active layout's main area.
- Text on gradients sits on white chips or a dark translucent card, never directly on the gradient.
- Muted text keeps at least 4.5:1 on its background in both themes.

## Performance

- One font file, no images required; the single file stays small enough to load instantly.
- No `loading="lazy"`, no `background-attachment: fixed`, no network requests.

## Real needs

- Every price, limit, customer, quote and safety claim is the user's own or listed in your reply as a placeholder.
- The replies are clearly samples; nothing pretends to call a live model.
- Forms either post to a real endpoint or say that nothing was sent.
