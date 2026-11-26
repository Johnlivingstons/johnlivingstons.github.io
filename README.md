# John Livingston — Academic Website

Files:
- `index.html`: the whole website (one file, works offline: double-click to preview)
- `images/`: your headshot and office photo (web-optimised)
- `brand/logo.svg`: your monogram
- `brand/brand-guide.md`: colours, fonts and how to use the brand

## Put it online for free (choose one)

### Option A: Netlify Drop (easiest, about 2 minutes)
1. Go to https://app.netlify.com/drop
2. Drag this whole `JohnLivingston-Website` folder onto the page.
3. Sign up (free) to keep the site. Under **Site configuration → Change site name**, set it to e.g. `johnlivingston` → your site becomes `https://johnlivingston.netlify.app`.
4. To update later: open the site in Netlify → **Deploys** → drag the folder again.

### Option B: GitHub Pages (good long-term, free)
1. Create a free account at https://github.com and a new **public** repository named `<your-username>.github.io`.
2. Click **Add file → Upload files**, drag in `index.html` and the `images` and `brand` folders, then **Commit**.
3. Go to **Settings → Pages**, Source: *Deploy from a branch*, Branch: `main` / root → Save.
4. In a minute or two your site is live at `https://<your-username>.github.io`.

### Optional: your own domain
Buy a domain such as `johnlivingston.in` (about ₹500–900/year from GoDaddy, Hostinger or Namecheap), then add it under Netlify **Domain management** or GitHub **Settings → Pages → Custom domain** and follow their DNS instructions.

## Editing content
Open `index.html` in VS Code or Notepad.
- **Publications**: find the list starting with `const P=[` near the bottom. Each line is one paper: `["Journal", year, "Title", "Authors", "Venue"]`. Add new papers at the top.
- **Text sections** (About, Research, Experience): edit the text between the tags.
- **Book links**: search for `amazon.in/s?k=` in the file. Replace each search link with your book's exact Amazon page (copy it from your KDP Bookshelf or the Amazon product page).
- **Photos**: replace the files in `images/` with the same names.
- **Ideas to add later**: Google Scholar / ORCID / LinkedIn links.
