# GitHub Pages site — setup steps

These files are the whole site. Upload all of them to a GitHub repo and follow the steps below.

## Important — read this first

This site is the **original** accusation-form document, presented as a webpage — not the criticism rewrite. The original states crime accusations (false police reports, doxxing, a sex-trafficking cult) as fact with no sources cited, names living people in connection with rape accusations, and includes an AI-generated photo and a topless selfie. Publishing it as-is carries real defamation risk. The criticism rewrite (`tania-dossier-criticism-DRAFT.md`) was built to reduce that risk. Get a media/defamation lawyer to review before publishing this version.

## Files

- `index.md` — the homepage. The full document as a webpage: all text plus all 27 screenshots in order.
- `images/` — the 27 screenshots from the document, at full quality.
- `tania-dossier.pdf` — the document as a PDF, linked from the bottom of the page as a download.
- `_config.yml` — site title and theme (Minima, GitHub's default).
- `CNAME` — placeholder. Replace `yourdomain.com` with your real domain before publishing, or delete the file if you don't have a domain yet.
- `README.md` — this file. It is not shown on the site.

## Steps

1. On GitHub, create a new **public** repository. Name it anything (for example `tania-dossier`). Do not add a README, .gitignore, or license when creating it — you are uploading your own files.
2. On the repo's main page, click **Add file → Upload files** and upload everything from this folder, including the `images` folder. (You can drag the whole folder in — GitHub keeps the structure.) Click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to `main`, folder to `/ (root)`. Click **Save**.
4. Wait a few minutes. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.
5. Buy a domain from a registrar (Porkbun, Namecheap, or Cloudflare — roughly $10–15/year) if you haven't already.
6. In the repo, open the `CNAME` file, click the pencil icon, and replace `yourdomain.com` with your domain. Commit the change. (You can also set it under **Settings → Pages → Custom domain**, which does the same thing.)
7. At your registrar, set the DNS records:
   - Apex domain (example.com): four A records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - Subdomain (www.example.com): one CNAME record pointing to `<your-username>.github.io`.
8. Wait for DNS to propagate (minutes to a few hours). Back in **Settings → Pages**, tick **Enforce HTTPS** once it becomes available.

## Notes

- The repo is public, so anyone can see these source files, including all screenshots.
- GitHub can take down content that violates its policies on harassment and private personal information. A complaint about this document is likely.
- To update the site later, edit `index.md` in the repo (pencil icon) and commit — the site rebuilds automatically in a minute or two.
- To take the site down, go to **Settings → Pages** and set the source to **None**, or delete the repo.
