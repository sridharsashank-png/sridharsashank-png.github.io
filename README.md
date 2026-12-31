# sridharsashank-png.github.io

A single-page portfolio. No build step: everything is in `index.html`.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole site: content, styles and scripts |
| `resume.pdf` | Opened by every "Download resume" button |
| `profile.webp` | Portrait cutout in the hero (optional) |
| `images/` | App screens and the first page of the paper |
| `og-image.png` | Preview image when the link is shared |

## Publish on GitHub Pages
1. On GitHub, create a public repository named exactly `sridharsashank-png.github.io`, or open it if it exists.
2. Choose **Add file > Upload files**, drag in everything in this folder, including the `images` folder, and commit to `main`.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. After a minute or two the site is live at https://sridharsashank-png.github.io/

## Update it
- **Text, jobs, skills, projects:** edit the `CONFIG` object in `index.html`.
- **Resume:** replace `resume.pdf`, keeping the same name.
- **Photo:** replace `profile.webp`. A transparent background works best. To use a JPG, change `photo` in `CONFIG`. If the file is missing, the wafer shows the initials SP instead.
- **Project pictures:** put a picture in `images/`, then add `shots: [['images/name.webp','What it shows']]` to that project in `CONFIG`. It replaces the drawing.
- **TODO markers:** search `index.html` for `[TODO`. To hide them all, set `showTodos: false` in `CONFIG`.
