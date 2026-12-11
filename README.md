# jonasjensen.eu

This repository holds Jonas Camargos-Jensen's website. After every push to `master`, GitHub Pages builds the site with Jekyll and serves it at <https://jonasjensen.eu>.

The site uses no theme and no build tools of its own: only a few templates, one stylesheet and one data file for the papers.

## Where things are

| To change | Edit |
|---|---|
| A paper, or the list of papers | `_data/papers.yml` |
| The links beside the photo | `_data/links.yml` |
| The introduction | `_pages/about.md` |
| Name, role, email address and photo | `_config.yml` |
| The privacy page | `_pages/privacy.md` |
| The CV and the papers' PDFs | `files/` |
| The look | `assets/css/site.css` |
| The page templates | `_layouts/` and `_includes/` |

## Add a paper

1. Add an entry to `_data/papers.yml`. The comment at the top explains each field, and the home page lists papers in the order they appear there.
2. Put the paper's PDF in `files/`.
3. To give the paper its own page, add a file to `_pages`. Google Scholar needs that page to index the paper.

   ```yaml
   ---
   layout: paper
   paper: <the paper's id>
   permalink: /papers/<the paper's id>/
   ---
   ```

Once a paper is public, never change its `id` or the name of its PDF. Both appear in addresses that Google Scholar and other sites link to.

## Limits of the layout

The left panel has a fixed height; a small laptop window fits an introduction of about 60 words and about eight links. The first comment in `assets/css/site.css` describes the layout.

## Preview on this Mac

Build the site into a folder outside the repository, then serve it:

```bash
bin/build-local /tmp/jonasjensen-site
```

```bash
python3 -m http.server 4174 --directory /tmp/jonasjensen-site
```

Open <http://localhost:4174> to view the preview. `bin/build-local` omits Google Analytics so previews are not counted as visits. It needs the gems in `vendor/bundle`, which git ignores. Running `bundle exec jekyll` does not work on this Mac; the script explains why.

## Publish

Push to `master`. GitHub builds the site in under a minute; if the build fails, it keeps serving the previous version.

Before pushing a template change, check that every page keeps its address and title, and that the paper pages keep their Google Scholar tags.

## Analytics and privacy

Keep the Google Analytics tag on every page: it also verifies the site for Google Search Console. The privacy page states what the site loads from other companies; update it whenever that changes.
