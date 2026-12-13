# Services page (archived 2026-12-13)

The freelance services page, FR and EN, with its includes and its data. Nothing here
is published: Jekyll skips folders that start with an underscore, and `_archive` is
also in `exclude` (`_config.yml`).

To publish it again, put every file back where it was:

| Here | Original place |
| --- | --- |
| `index.html` | `services/index.html` |
| `en/index.html` | `en/services/index.html` |
| `_includes/services.html`, `_includes/offer-row.html` | `_includes/` |
| `_data/offers.yml`, `_data/services_page.yml` | `_data/` |

Its CSS is still in `assets/css/site.css` (sections 8 and 9, and the FAQ).
The home offers, the offer field of the contact form and the structured data of the
offers (`_includes/jsonld.html`) were removed: see the git history.
