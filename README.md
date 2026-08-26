# Muhtsan Ahmad — SEO & Digital Marketing Agency Website

This is a complete, ready-to-deploy static website.

## Deploy to Vercel (2 minutes)

1. Go to https://vercel.com/new
2. Drag and drop this whole folder onto the page
   (or drag just the two files: `index.html` and `vercel.json`)
3. Framework preset: choose **"Other"**
4. Click **Deploy**
5. Vercel gives you a live URL like `yourproject.vercel.app`

No build step, no environment variables, no database needed — it's a single static file.

## Important things to do after deploying

### 1. Activate the contact form emails
The "Contact" form and the hero "Analyse your website" box send email via **Formspree**,
already pointed at `muhtsana@gmail.com`. The **first time** anyone submits either form,
Formspree will send a confirmation email to that inbox — click the link inside it once.
After that, every submission arrives in the inbox automatically, no further setup needed.

If you want a dashboard, submission history, or spam filtering, create a free account at
https://formspree.io and swap the form `action` URLs for your own form endpoint
(`https://formspree.io/f/xxxxxxxx`) instead of the direct-email address currently used.

### 2. Change the blog admin password
Blog CMS login is at `yourdomain.com/#admin`.
Default credentials:
- Username: `admin`
- Password: `muhtsan2026`

**Change this password before sharing the live link with anyone.** Open `index.html`,
search for `ADMIN_PASS`, and change the value. This is a client-side password only —
fine for keeping casual visitors out, but not bank-grade security since the code is
visible in "View Source." Don't use a password you reuse elsewhere.

### 3. Understand the blog CMS's real limitation
Posts written in the admin panel save only inside **your own browser** (localStorage).
They will:
- NOT appear on the site for other visitors
- NOT be indexed by Google
- NOT sync across devices or browsers

This CMS is a drafting/preview tool, not a real publishing system. For an SEO blog that
actually ranks and reaches visitors, the site needs to move to WordPress or a real
backend + database — ask me when you're ready to make that jump, and I can help plan it.

## What's included
- Full agency homepage (hero, services, pricing, process, FAQ)
- 24 real case studies (click any card to open the full write-up)
- Blog section + demo CMS with Yoast-style SEO checklist
- Contact form + floating WhatsApp button (+92 317 0016092)
- Basic on-page SEO meta tags (title, description, Open Graph)
