# Sutra website

The Sutra corporate site: eight pages, a working demo request form, and layouts for desktop, tablet and phone. Built with Next.js and React.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FYOUR-ORG%2Fsutra-website&project-name=sutra-website&repository-name=sutra-website)

## Put it live

**1. Push this folder to GitHub.** Create an empty repository (private is fine), then:

```bash
git init -b main
git add .
git commit -m "Sutra website"
git remote add origin https://github.com/your-org/your-repo.git
git push -u origin main
```

**2. Deploy.** There are two ways:

- **Import (best for the live site).** In Vercel, choose **Add New > Project**, pick the repository and press **Deploy**. Every later push to `main` goes live by itself.
- **The Deploy button above.** Point it at your repository once, then commit the change:

  ```bash
  npm run set-repo -- https://github.com/your-org/your-repo
  ```

  The button makes a *new copy* of the repository in the account of whoever presses it, and deploys that copy.

There are no build settings to choose. The site works straight away, except for sending the form.

**3. Turn on the form.** Add the three `CONTACT`/`RESEND` values from the table below under **Settings > Environment Variables**, then redeploy. Until then, visitors who submit the form see a message that it could not be sent.

**4. Fill in the company details.** Edit `lib/site.js`. Run `npm run check` to list what is still open.

## Accounts and keys

| Account | Needed for | Required |
| --- | --- | --- |
| [GitHub](https://github.com) | Holding the code | Yes |
| [Vercel](https://vercel.com) | Hosting | Yes |
| [Resend](https://resend.com) | Emailing demo requests to you | For the form |
| A domain registrar | Your own address | Optional |

| Environment variable | What to enter |
| --- | --- |
| `RESEND_API_KEY` | A key from Resend > API Keys, with sending access |
| `CONTACT_FROM_EMAIL` | The sender, such as `Sutra Website <website@yourdomain.com>`. Verify the domain in Resend first |
| `CONTACT_TO_EMAIL` | The inbox for demo requests. Separate several with commas |
| `NEXT_PUBLIC_SITE_URL` | Optional. Your public address, such as `https://www.yourdomain.com` |

Keys belong in Vercel or in `.env.local`, which Git ignores. Never put them in the code.

## Costs

Checked in December 2026. Confirm on each provider's pricing page.

| Service | Cost |
| --- | --- |
| Vercel | Pro, from $20 a month with one deploying seat. The free Hobby plan is for personal, non-commercial use only, so a company site needs Pro |
| Resend | Free up to 3,000 emails a month and 100 a day |
| GitHub | A free account is enough |
| Domain | Set by your registrar, billed yearly |

## Run it on your computer

You need [Node.js](https://nodejs.org) 24.

```bash
npm ci
cp .env.example .env.local   # optional, only to test the form
npm run dev
```

Open http://localhost:3000.

| Command | What it does |
| --- | --- |
| `npm run dev` | Runs the site and reloads as you edit |
| `npm run build` | Makes the production build |
| `npm start` | Runs the production build |
| `npm test` | Tests the form's checks |
| `npm run check` | Lists company details and keys still missing |
| `npm run set-repo -- <url>` | Points the Deploy button at your repository |

## Use your own domain

1. In Vercel, open the project, then **Settings > Domains > Add Existing**, and enter the domain. Accept the suggested `www` version too.
2. Vercel shows the DNS records to add: an **A** record for the main domain and a **CNAME** for `www`. Copy the exact values it shows, because they can differ by project.
3. Add them where your DNS is managed. Leave the existing **MX** records alone so email keeps working.
4. Wait until Vercel marks the domain as valid. It sets up HTTPS for you.
5. Set `NEXT_PUBLIC_SITE_URL` to the address you chose and redeploy, so search engines get the right links.

## Where things are

```
app/                  One folder per page, plus the form's API, sitemap and robots.txt
  api/contact/        Checks a demo request and emails it through Resend
components/           Header, footer, form, product mockups and the demo player
lib/site.js           Company details to fill in
lib/styles.js         Shared text, button and layout styles
lib/contact.js        The form's validation and email text
public/fonts/         Self-hosted fonts
public/images/        Images, including the 18 demo frames
tests/                Tests for the form
```

**Updating the regulations.** The timeline is in `components/RegulatoryTimeline.jsx` and appears on two pages. The tables are in `app/regulatory-landscape/page.jsx`. Change the "Last verified" date in every place it appears (search for `26 December 2026`).

**Adding photos.** Put files in `public/images` and set their paths in `lib/site.js`.

## The form's protection

The server checks every field again, accepts posts only from this site's own pages, ignores bots that fill a hidden field, and allows five requests per visitor in ten minutes. That last limit is kept in memory, so each server instance counts separately. If spam becomes a problem, add a rate-limit rule in Vercel's firewall.

## Licence

All rights reserved. See [LICENSE](LICENSE). The fonts have their own open licences in `licenses/`.
