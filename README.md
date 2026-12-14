# Stride launch email (EDM sample)

A responsive HTML email announcing Stride on the App Store, built with MJML as an EDM portfolio piece.

- `stride-launch.mjml`: source
- `stride-launch.html`: compiled email (table layout, inline styles, Outlook conditional comments)

Build:

```bash
npm install
npx mjml stride-launch.mjml -o stride-launch.html
```

Checked in a desktop (600px) and mobile (375px) browser view. Not yet tested in real Gmail or Outlook clients.
