# Heavy Metal Construction Group — website

Static HTML redesign of [heavymetalgroup.ca](https://heavymetalgroup.ca/). Plain HTML and CSS with a little vanilla JavaScript. There is no build step: open `index.html` in a browser or serve the folder from any static host.

## Pages (33)

| Group | Files |
|---|---|
| Home | `index.html` |
| Services (6) | `structural-steel.html`, `decking.html`, `steel-stud.html`, `cladding.html`, `insulated-metal-panels.html`, `architectural-metal.html` |
| Service areas (6) | `vancouver.html`, `richmond.html`, `burnaby.html`, `surrey.html`, `langley.html`, `coquitlam.html` |
| Projects | `projects.html` (filterable gallery, e.g. `projects.html?trade=decking`) and 12 `project-*.html` detail pages |
| Company | `about.html`, `safety.html`, `careers.html`, `contact.html` |
| Legal | `privacy.html`, `accessibility.html`, `sitemap.html` |

Also included:

- `images/`: photos, partner logos, the steel-beam "H" mark and its favicons.
- `sitemap.xml` and `robots.txt`, for search engines.

## Before launch

- **Forms:** the contact, estimate and careers forms use `action="#"`. Connect them to a form handler or the CMS.
- **Page addresses:** links between pages use `.html` files. The structured data and `sitemap.xml` use the live site's paths, for example `https://heavymetalgroup.ca/decking/` and `/projects/<slug>/`. Keep the two in line, or update `sitemap.xml`.
- **Content to confirm:**
  - project names and locations: names come from the WordPress media library titles. Still unnamed there: Waterfront Roof Deck, Burrard Inlet Steel Frame, Commercial Roof Deck, Industrial Roof Deck, Metal Screen Wall. City to confirm: Applewood Nissan, Advanced Material Handling
  - local city details
  - business hours
  - safety documents list
  - privacy policy (needs legal review)
- **After launch:** submit `sitemap.xml` to Google Search Console and Bing Webmaster Tools.
