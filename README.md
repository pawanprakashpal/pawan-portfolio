# Pawan Prakash Pal — Portfolio

Personal portfolio site. Plain HTML + CSS, no build step.

## Local Preview

Just open `index.html` in a browser. That's it.

Or run a simple local server if you prefer:

```bash
# Python (any version)
python -m http.server 8000

# Or with Node (if installed)
npx serve .
```

Then visit `http://localhost:8000`.

## Deploy to Vercel

### One-Time Setup

1. Create a free account at https://vercel.com (sign in with GitHub)
2. Install the Vercel CLI (optional, for command-line deploys):
   ```bash
   npm install -g vercel
   ```

### Option A: Deploy via GitHub (Recommended)

This auto-deploys every time you push to GitHub.

1. Create a new GitHub repo named `pawan-portfolio` (private or public)
2. Push this folder to that repo:
   ```bash
   cd c:/_work/pawan-portfolio
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/pawanprakashpal/pawan-portfolio.git
   git push -u origin main
   ```
3. Go to https://vercel.com/new
4. Click "Import" next to the `pawan-portfolio` repo
5. Leave all defaults (Framework: Other, no build command needed)
6. Click "Deploy"

Vercel will give you a free URL like `pawan-portfolio.vercel.app` within 60 seconds.

### Option B: Deploy via CLI (Faster, one-off)

```bash
cd c:/_work/pawan-portfolio
vercel
```

Follow the prompts. Vercel creates a free URL immediately.

## Custom Domain (Optional)

Once you're happy with the site on `*.vercel.app`, you can add a custom domain:

### Buy a Domain

Recommended registrars:
- **Cloudflare Registrar** — ~$10/year for `.dev`, no markup
- **Porkbun** — competitive prices, no upsells
- **Namecheap** — popular but adds fees at renewal

Suggested domains:
- `pawanpal.dev` (~$12/year)
- `pawanprakashpal.com` (~$10/year)
- `pawanpal.io` (~$32/year)

### Connect to Vercel

1. In your Vercel project dashboard, go to Settings → Domains
2. Add your domain (e.g., `pawanpal.dev`)
3. Vercel shows you the DNS records to add (usually a CNAME and/or A record)
4. Add those records at your registrar's DNS panel
5. Wait 5-30 minutes for propagation
6. Vercel auto-issues a free SSL certificate

Done. Your portfolio is now live at `https://yourdomain.com`.

## Updating Content

To update the site:

1. Edit `index.html` for content changes
2. Edit `style.css` for visual changes
3. Commit and push:
   ```bash
   git add .
   git commit -m "Update content"
   git push
   ```
4. Vercel auto-deploys the new version within 60 seconds

## File Structure

```
pawan-portfolio/
├── index.html       # Main page (all content lives here)
├── style.css        # All styling
├── vercel.json      # Vercel config (security headers, caching)
├── robots.txt       # Search engine instructions
├── sitemap.xml      # Sitemap for SEO
├── .gitignore       # Files to exclude from git
└── README.md        # This file
```

## SEO Notes

The site is set up for SEO out of the box:

- Proper `<title>` and `<meta name="description">`
- Open Graph tags for LinkedIn/Twitter previews
- JSON-LD structured data (Person schema)
- Semantic HTML (`<main>`, `<section>`, `<article>`, `<nav>`)
- Mobile-responsive
- Fast loading (no JS, single CSS file, system fonts)

To rank for your name on Google:
1. Add this URL to your LinkedIn profile (Contact info → Websites)
2. Link to it from your blog
3. Submit the sitemap to Google Search Console (free): https://search.google.com/search-console

Within 2-4 weeks Google indexes you and the site appears on page 1 of Google search results for "Pawan Prakash Pal."

## Things to Update Before Going Live

- [ ] Replace `onlypawanpal@gmail.com` if you want a different contact email
- [ ] Update the OG URL in `<meta property="og:url">` once you have your final domain
- [ ] Update the canonical URL in `sitemap.xml` once you have your final domain
- [ ] Consider adding a small profile photo (currently uses a clean P-monogram favicon)
- [ ] Verify all external links work (LinkedIn, GitHub, blog)
