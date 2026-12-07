# Kennedy & Smith Mechanical website

Static site served by Cloudflare at https://kandsmechanical.com. It went live on December 7, 2026.
`_worker.js` is the old preview password gate. It is no longer used.

## Change something

1. Copy and settings are in `src/content.py`. The phone number, hours, home town, PA registration number
   and Housecall Pro tokens are all in the `SITE` block at the top and feed every page.
   The two owners and their email addresses are in `OWNERS` just below it.
2. Layout is in `src/build.py`, styles in `css/site.css`, behaviour in `js/site.js`.
3. Run `python3 src/build.py`. It rewrites the `.html` files, `sitemap.xml` and `robots.txt` in the repo root.
   Do not edit those by hand. A page that is dropped from the build is deleted from the repo root as well.

`python3 src/build.py --bundle` also writes `preview/index.html`, the whole site in one file,
for sharing somewhere that cannot load Housecall Pro. Booking buttons there open Housecall Pro in a new tab.

## View it locally

    python3 -m http.server 8095

Then open http://localhost:8095. Online booking and the request form load from Housecall Pro, so they need internet.

## Housecall Pro

- Every "Book online" button opens the Housecall Pro booking window on the page. If their script is blocked,
  the button falls back to the same booking page in a new tab.
- The contact page embeds the Housecall Pro lead form. Submissions land in Housecall Pro as leads.
- What a customer can pick in the booking window comes from the Housecall Pro Price Book, not from this site.
  Each service there has a "Show the service in Online Booking" switch and a "Book this service as a Job or
  Estimate" choice. To offer only "Request an appointment" and "Request an estimate", add those two as
  services, switch them on, and switch every other service off.

## How the services are organised

The site is built around two trades, Plumbing and HVAC, both in `src/content.py`.

- `PLUMBING` is the plumbing page. The services listed on it are the entries in `SERVICES` marked
  `"parent": "plumbing"` (water heaters, water filtration and softeners). Each has its own page.
- The `hvac` entry in `SERVICES` is the HVAC page. Its `commercial` block is the rooftop unit section,
  reached at `hvac.html#commercial`, and its `split` block is the pair of cards on the services page.
- `HOME_INTRO` is the first paragraph on the home page and `TRIAGE` is the "What do you need?" box beside it.

## Reviews

The Google Business Profile link, rating and review count are in `SITE` in `src/content.py`
(`google_profile`, `google_rating`, `google_review_count`, `google_as_of`). The home page shows the rating
with a button to read the reviews, the footer links to them, and the link is passed to search engines.
The rating and count are typed in by hand, so refresh them from the profile now and then.

To quote reviews on the page itself, paste the ones the owner picks into `REVIEWS`. They appear above the rating.

## Job photos

Every photo on the site is one of the owners' own installs. To add or change one:

1. Put the original phone photo (.heic or .jpg) in a folder outside this repo.
2. Add a row for it to `PHOTOS` in `src/jobphotos.py`: file name, output name, shape and crop.
3. Run `python3 src/jobphotos.py <that folder>` (needs `pip install pillow pillow-heif`).
   It writes `img/job-<name>.webp` and a half-size copy, all with the same crop shape and grade.
4. Give the photo an alt text and a caption in `JOBS` in `src/content.py`, then use its name in a service's
   `photo`, `side` or `jobs`, or in `HOME_JOBS`.

The script drops camera data on the way out. The originals carry GPS coordinates of customers' homes,
so never copy an original into `img/`.

## Going back to a private preview

- Set `"preview": True` in `SITE` and run the build. That brings back the checklist button and the noindex tag,
  and closes `robots.txt` to search engines.
- To bring back the password gate, add `"main": "_worker.js"` to `wrangler.jsonc` and `"run_worker_first": true`
  inside `assets`.

## Credits

County outlines on the service-area map: OpenStreetMap contributors (ODbL).

## Hosting

The site is served by GitHub Pages from the `main` branch, root folder. `CNAME` holds the domain and
`_config.yml` keeps `src/` and the Cloudflare files off the published site. The domain's DNS points at
GitHub: four A records for `@` (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a
CNAME for `www` to `jasonkemp21.github.io`. Every push to `main` goes live within a minute or two.
