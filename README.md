# Brainnovate 2026 – Projects (QR site)

One website for the audience's phones, opened from a single QR code.

| Page | Folder | What it is |
|---|---|---|
| Home | `index.html` | The page the QR code opens: three cards, one per project |
| Brainnovate 2026 Expo Map | `brainnovate/` | **Public copy**: no student names, projects or school photos |
| Central Vista & Parliament | `central-vista/` | 3D tour with recorded voice (`voice/`, English + Hindi) |
| Nalanda Mahavihara · Complete Campus | `nalanda/` | 3D tour with recorded voice (`voice/`, English + Hindi) |

Keep each `voice/` folder next to its `index.html`, or the narration falls back to the phone's own voice.

## Publish on GitHub Pages (free)

1. Sign in at github.com and create a **new public repository**, e.g. `brainnovate-2026`. Don't add a README.
2. Upload this folder in one of two ways:
   - **Website:** on the new repo page choose *uploading an existing file* and drag in **everything inside this folder**
     (`index.html`, `README.md`, `.nojekyll`, and the `brainnovate`, `central-vista` and `nalanda` folders). Commit.
   - **Git (already set up here):**
     ```
     git remote add origin https://github.com/<your-username>/brainnovate-2026.git
     git push -u origin main
     ```
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. After 1–2 minutes the site is live at
   `https://<your-username>.github.io/brainnovate-2026/`
5. Make the QR code from **that link** (the home page), and test it on an Android phone and an iPhone using mobile data.

## Updating

Replace the files and commit again; the QR code stays the same because the link doesn't change.
The Brainnovate public copy must always be rebuilt from the data-free build, never copied from the
full `Brainnovate_2026.html` used on the digital board.
