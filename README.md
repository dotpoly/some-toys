# some.toys

> A field guide to gentle machine intelligence.

<img src="assets/workbench/readme-groovy-fox.png" alt="A groovy illustrated fox wearing a moss-green scarf" width="220" align="right" />

### A note from the path

The fox arrived after the rain, wearing a moss-green scarf and carrying no obvious purpose. He sat by the clearing until someone noticed him, then walked a small circle around the blue egg as if checking that it was warm. At dusk he slipped back beneath the ferns, leaving a single bright thread caught on a branch.

We think of him as a future field companion: not a product, not a promise, just a gentle prompt to pay attention. If he appears again, the guide will make room for his name.

**some.toys** is a small, static story site for future artificial-animal companions: objects imagined as things to encounter slowly, understand clearly, repair over time, and never mistake for a replacement for human care.

It begins with **Boagaphish**—a dream image of a boy finding a tiny cat in a blue egg beneath an autumn tree—and follows that image into a more practical question: what would it mean to make companion technology with presence, limits, and dignity?

The current site is deliberately not a shop. Its “sightings” are studies and directions, not available products or pre-orders.

<br clear="right" />

## Read the site

Open [index.html](index.html) directly in a browser, or serve this folder locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

There is no build step, package manager, or runtime dependency.

## What is here

- **The field guide** — [index.html](index.html), the complete responsive one-page site.
- **Boagaphish** — [stories/boagaphish-origin.md](stories/boagaphish-origin.md), the origin story behind the site’s tone and questions.
- **Published imagery** — [assets/published](assets/published), the optimized WebP illustrations used by the page.
- **Workbench imagery** — [assets/workbench](assets/workbench), original PNG artwork and future forest-character material. These files are kept out of the live page until they are intentionally promoted.
- **Crawler context** — [llms.txt](llms.txt) is a concise guide for language-model tools; [robots.txt](robots.txt) permits ordinary crawling.
- **Favicon** — [favicon.svg](favicon.svg), the spark mark.

## Working with images

Keep the distinction intentional:

| Location | Purpose |
| --- | --- |
| `assets/published/` | Optimized, page-referenced images ready to ship. |
| `assets/workbench/` | Source art, studies, and assets that may be used in a later iteration. |

When promoting an illustration, export an appropriately sized WebP to `assets/published/`, update its reference in `index.html`, and retain the original in `assets/workbench/`.

## Publishing checklist

Before publishing, confirm that:

- all links and mailto addresses point to their final destinations;
- only approved files in `assets/published/` are referenced by the page;
- the site title, description, and crawler guide still describe the current direction;
- the deployed host serves `index.html`, `robots.txt`, `llms.txt`, and `favicon.svg` from the site root.

## Related work

- [emotional.toys](https://emotional.toys/) — Supertoys research and prototype studies.
- [dotpoly.github.io](https://dotpoly.github.io/) — dotpoly’s wider public project space.
- [SMTWAA](https://cartheur.com/pages/smtwaa/) — Shared Meaning Through Warm Artificial Animals, Cartheur’s companion-technology research and design framework.

## License

See [LICENSE](LICENSE).
