# RE World HTML site with data from Odoo Online (no API key)

```
Odoo Online (products, blog)  ──public pages──►  tools/sync_odoo.py  ──►  js/products-data.js
        e.g. re-world.odoo.com                    (every hour, free)        js/news-data.js
                                                                                 │
Visitors  ◄──────────────────────────  www.re-world.com (this HTML site)  ◄─────┘
Quote form ──email──► Odoo CRM sales alias ──► new lead in CRM
```

- **No API key, login or paid Odoo feature.** The sync reads the same public pages any visitor sees: shop categories, product pages and the blog feed.
- **Your team only works in Odoo.** Add a product, publish it, write a blog post: the website shows it after the next sync, within the hour. Unpublish a product and it disappears.
- **The design is unchanged.** Only the data source changed.

## What comes from Odoo

| On the website | From Odoo |
|---|---|
| Buy page: every machine, families, filters, compare | The public shop category pages (RELift, RE Move, RE Weld, RE Power, RE Used), all result pages |
| Model, type, height, power | The product name, e.g. "RELIFT RE17AJLI 17M Art Battery Boom Lift (Lithium)". If the name doesn't give the power, it comes from the product page. |
| Product page: description, specifications, photo | The public product page: sales description, specification table and attributes, main image |
| Photos | Loaded straight from Odoo's image links |
| Height scale and lift finder | The same product data |
| Home page news | The blog's public feed (`/blog/resources-32/feed`), newest 3 posts |

These stay in the website files, because Odoo has no public page for them: contact numbers (in `js/main.js`, `CONFIG`), depots, the RE Parts catalogue and the static page text.

## Setup

### 1. Give Odoo its own address
The HTML site takes **www.re-world.com**, so Odoo needs a different address. Choose one:

- **The Odoo Online address you already have,** such as `https://re-world.odoo.com`. You can find it at odoo.com → My databases. No setup needed.
- **A subdomain** such as `https://shop.re-world.com`. Add it in Odoo: Website → Configuration → Settings → Domain, then point that name at Odoo in your DNS.

Keep the Odoo website **published**. The sync reads its public pages.

### 2. Put the site on GitHub (free hosting and free hourly sync)
1. Create a GitHub repository and upload this folder.
2. Repository → **Settings → Secrets and variables → Actions → Variables** → add `ODOO_URL` with the Odoo address from step 1. It's not a secret, and no key is needed.
3. Repository → **Actions** → enable workflows → open "Sync data from Odoo" → **Run workflow** for the first sync.
4. Repository → **Settings → Pages** → deploy from the `main` branch. Under "Custom domain", enter `www.re-world.com`, then update your DNS as GitHub shows.

From then on the sync runs **every hour**. It changes the site only when something changed in Odoo.

**If you host somewhere else** (cPanel, your own server), run `python3 tools/sync_odoo.py` on a schedule, for example with cron every hour, then upload the two data files. The script needs Python 3.9+ and nothing else.

### 3. Quote requests into Odoo CRM
Odoo turns every email sent to a sales team's email alias into a CRM lead. In Odoo, go to **CRM → Configuration → Sales Teams → your team → Email alias** and note the address, e.g. `sales@re-world.odoo.com`.

In `js/main.js`, `CONFIG`:
- `crmEmail`: that alias.
- `formEndpoint`: optional. If it's empty, the form opens the visitor's email app with the request ready to send. For one-click sending without an email app, use a form-to-email service and put its URL here. Netlify Forms, Formspree, or your host's mailer all work; have it forward to the CRM alias.

### 4. Contact details
Replace the test numbers in `js/main.js` → `CONFIG`: phone, WhatsApp, email.

## Running the sync by hand

```bash
python3 tools/sync_odoo.py --odoo-url https://re-world.odoo.com --dry-run   # check, write nothing
python3 tools/sync_odoo.py --odoo-url https://re-world.odoo.com             # update the data files
```

Settings are in `tools/sync-config.json`: Odoo address, which categories count as families, blog feed, how many news posts, and the safety limits.

## Safety built in

- **Odoo unreachable, or a category fails to load:** nothing is overwritten, so the site keeps the last good data. The GitHub run shows as failed, and GitHub emails you.
- **Product count drops by more than half compared with last time:** nothing is overwritten unless you run with `--force`. This protects against a temporary Odoo problem emptying the website.
- **Files are written in one step,** so visitors never see a half-written file.

## Keeping data clean in Odoo

- **Product names:** keep the pattern "RELIFT &lt;model&gt; &lt;height&gt;M &lt;type&gt; &lt;power&gt; …". The site reads model, height, type and power from it.
- **Specifications:** come from the product page's specification table. Enable eCommerce → **Product Comparison Tool**, and add attributes such as Working Height and Platform Capacity.
- **Products shown:** only **published** products in the five family categories appear.
- **Names that repeat:** if two products share a model code, e.g. battery and diesel RE20AJ, the site tells them apart. Clearer names in Odoo are still better.

## If something looks wrong after an Odoo update

Odoo occasionally changes its page layout. The reading logic is in `tools/sync_odoo.py`:
- `read_listing` reads the shop cards.
- `read_product_page` reads product pages.

Run with `--dry-run` to see what it reads. The safety checks keep the live site unchanged until it's fixed.

## Rental fleet (Rent menu)

The sync also reads the six Rentease categories that make up the Rent menu on the Odoo site
(boom, scissor, vertical, spider, deck rider, mast climber; see `rent_categories` in
`tools/sync-config.json`) and writes `js/rentals-data.js` (`window.RE_RENTALS`).
`js/rent.js` uses it for the Rent dropdown (machine counts and height ranges) and the
"Machines for rent" list on the rent page. To show a new rental machine on the website,
publish it in the right Rentease category in Odoo; the next hourly sync picks it up.
If a rental category can't be read, the current rental file is kept unchanged.
