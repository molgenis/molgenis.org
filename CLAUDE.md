# molgenis.org

The public website of MOLGENIS, built with Jekyll. The repo is public. `.claude` is my shared
config, `.plan` is this site's store (`molgenis-org-plan`), and `.knowledge` is the studio's
knowledge folder, read-only from here.

## Audiences

A story's Goal names its WHO from this list. The roles after each audience are the readers a
review reads the page as.

- Researchers looking for data, tools or a platform: a scientist, a PhD student
- People choosing infrastructure for a consortium: a principal investigator, a project manager, a
  data manager
- Funders and reviewers checking track record: an evaluator, a programme officer
- Partners and communities already on MOLGENIS: a data steward, a community coordinator
- Developers who might use or contribute: a research software engineer
- Operators who install and run a MOLGENIS site: an IT administrator, a functional admin

## Build and check

- `bundle exec jekyll build` builds the site into `_site/`. CI also runs `bundle exec jekyll doctor`
  first. `.circleci/config.yml` is the source of truth for both.
- `jekyll server` serves it locally while you edit. Start it as a background task and stop it when
  done.
- No test suite is tracked. Check a change to a layout, an include or the CSS by viewing the built
  page at 375, 768 and 1280 px wide.
- A pull request gets a preview at `preview-molgenis-org-pr-<number>.dev.molgenis.org`, built by
  CircleCI. Closing the PR deletes it.

## Where things go

| Path | What it holds |
|------|---------------|
| `_layouts/`, `_includes/` | Page shells and shared fragments |
| `_tools/`, `_partners/`, `_communities/`, `_posts/` | Jekyll collections, one file per item |
| `assets/`, `images/`, `attachments/` | CSS, images and downloads |
| `*.md` at the root | The top-level pages |

## Writing site text

Site text is published, so the `knowledge` skill's sensitivity rules bind on it. A passage drawn
from a file in `.knowledge` that is not marked public goes into the story's list for the owner,
never straight onto a page.
