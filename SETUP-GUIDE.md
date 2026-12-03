# Neveen Francis Portfolio: setup and editing guide

Your site is two parts kept apart on purpose:

- **The design**: `index.html`. You never need to open it.
- **Your content**: `content/site.json` (all text, the order of everything) and the `images` folder (all photos). You edit these through a visual editor, **Pages CMS**, never by hand.

Total cost: **$0**. An optional custom domain (like neveenfrancis.com) is about $10–20 a year.

| Service | What it does | Cost |
|---|---|---|
| GitHub | Stores your site's files | Free |
| Cloudflare Pages | Puts the site online | Free |
| Pages CMS | Forms for editing text and uploading photos | Free |

---

## One-time setup (about 30 minutes)

### 1. Create a GitHub account
Go to **github.com/signup** and create a free account.

### 2. Put the site files on GitHub
1. Unzip **neveen-francis-portfolio.zip** on your computer.
2. On GitHub, click **+** (top right) → **New repository**.
3. Name it `neveen-francis-portfolio`. Choose **Public** or **Private** (either works). Click **Create repository**.
4. On the next page, click **uploading an existing file**.
5. Open the unzipped folder, select everything inside it (`index.html`, `content`, `images`, and this guide), and drag it all onto the GitHub page. Click **Commit changes**.
6. **Add the editor's settings file.** It starts with a dot, so your computer hides it and it won't upload by dragging.
   - In your repository, click **Add file** → **Create new file**.
   - Name it exactly: `.pages.yml`
   - Open `pages-config.txt` from the unzipped folder, copy all of it, and paste it into the large box.
   - Click **Commit changes**.

### 3. Put the site online with Cloudflare
1. Create a free account at **dash.cloudflare.com/sign-up**.
2. Go to **Workers & Pages** → **Create** → choose the **Pages** option → **Connect to Git**.
3. Connect your GitHub account and pick `neveen-francis-portfolio`.
4. Build settings: **Framework preset: None**. Leave the build command **empty**. Build output directory: `/`
5. Click **Save and Deploy**. After about a minute your site is live at an address like `neveen-francis-portfolio.pages.dev`.

From now on, every change you save in the editor goes live automatically, usually within a minute or two.

### 4. Connect the editor
1. Go to **app.pagescms.org** and click **Sign in with GitHub**.
2. When asked, install the Pages CMS app on your `neveen-francis-portfolio` repository.
3. Open the repository. You'll see **Portfolio** in the sidebar. That's your whole site in one form.

### 5. (Optional) Your own domain
Buy a domain from any registrar (Cloudflare sells them at cost). In Cloudflare, open your Pages project → **Custom domains** → **Set up a custom domain**, and follow the steps.

---

## Everyday editing in Pages CMS

Open **app.pagescms.org** → your repository → **Portfolio**. Make changes, then click **Save**. The live site updates within a couple of minutes.

**Add descriptions and credits to a project**
Sections → open the section → Projects → open the project. Fill in **The Project**, **My Role** and **Contributions** (one responsibility per line item). Under **Credits**, add a row for each credit (Credit: *Stylist*, Name: *Jamie Mizrahi*). When credits are complete, clear the **Credits note** so the "to be added" line disappears.

**Add a new project**
Open a section → Projects → **Add an entry**. Fill in Talent and Publication/brand/event, then add photos. **The first photo is the cover** shown on the section page.

**Reorder projects or photos**
Drag items in the list. The site follows the order you see.

**Add a new section** (e.g. Campaigns)
Sections → **Add an entry** → give it a name and add projects. It appears in the menu automatically. Sections with no projects yet show "New work coming soon."

**Replace the homepage photo**
Homepage cover → Cover photograph → upload a new image. If the new photo has a different main colour, update **Colour around the photo** too.

**Update your biography, portrait, email or phone**
These are at the top (email, phone) and bottom (Biography) of the Portfolio form. Clearing the phone field hides it from the site.

### Tips
- **Upload the largest, original photo you have.** The site never stretches an image beyond its real size, so small files appear small.
- Fill in **Photo description** for each image: one plain sentence describing the look. It helps screen readers and search engines.
- Leave a blank line between paragraphs in the longer text boxes.
- Page addresses come from the talent and title, e.g. `yoursite.com/#madelyn-cline-dossier`. Renaming a project changes its address.
