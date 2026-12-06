# SmartRoom Guardian — Web-Based Project Report

Web report for the **EGB 4143 Real-Time Embedded Systems** project (September 2026).

- **Students:** Brendon Lee Jian Hao (22007397) · Alan Koo Nge Xun (22007562)
- **Instructor:** Assoc Prof Ir. Dr. Mohd Zuki Yusoff
- **GitHub:** [https://github.com/AlanKNX/Embedded-Project.git]

## Files

```
smartroom-guardian/
├── index.html      # the entire report (single self-contained page)
├── assets/         # figures, flowcharts, schematics and evidence photos
└── README.md
```

Open `index.html` in a browser to view it locally. No build step or server is required.

## Deploy to GitHub Pages

1. Create a repository named `smartroom-guardian` and push these files to it.
2. Go to **Settings → Pages**, and set the source to the root of the `main` branch.
3. The report will be live at `https://<user>.github.io/smartroom-guardian`.

## Add the demonstration video

Open `index.html` and find the **Video demonstration** section (`id="video"`).
Replace the placeholder box with an `<iframe>`:

```html
<iframe width="100%" height="440"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="SmartRoom Guardian demo" frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen style="border-radius:16px"></iframe>
```

Use the YouTube **embed** URL (`https://www.youtube.com/embed/…`), not the watch URL.
For Google Drive, use a public preview link.

## Notes on the evidence images

The figures (block diagram, schematic, boot sequence, task diagram, flowcharts,
serial log) are mapped to their captions exactly as they appear in the PDF.

The acceptance-test evidence under **Results** uses your own full-resolution
screenshots and photos (from `Control_lamp_alaram_remotely.zip`), with the
remaining items (OLED status, Insights, recovery) taken from the PDF. Skim that
section once and, if any image landed under the wrong requirement, just swap the
`src` filename in `index.html` — each figure is a self-contained block.

## Customising

- **Cover image** — `assets/cover_logo.jpg` is the image from your report cover;
  swap it for a clean prototype photo if you prefer.
- **Colours** — the palette is defined by CSS variables in `:root` at the top of
  the `<style>` block (`--brand`, `--accent`, etc.).
