# Reelign website

Source for the Reelign website. GitHub Pages builds and publishes it automatically after every upload.

## Editing content (from github.com, no command line)

1. Open the file in the repository and use the pencil icon to edit it, or choose **Add file > Upload files** and drag a file in. When replacing a file, use exactly the same file name.
2. Commit to the **main** branch. The site updates in a few minutes.

| To change | Edit this file |
|---|---|
| Home page text | `index.md` (hero text and three cards are at the top, between the `---` lines) |
| Product page | `product.md` |
| Team page introduction | `team.md` |
| Contact page | `contact.md` |
| Email address, location, LinkedIn, status statement | `_config.yml` |
| A team member | `_team/firstname-lastname.md` (add a file to add a person, delete it to remove one) |
| Photos and logo | `assets/images/` |

Keep the block of text between the two `---` lines at the top of each file. Keep the quotes around text in `_config.yml` and in the top block of `index.md`.

## To do

- Replace the placeholder email address `info@reelign.com` in `_config.yml`.
- Add a photo for Ryan Lo (see the comment in `_team/ryan-lo.md`).
- Edit the draft device description in `index.md` and `product.md`.

## Folders you normally leave alone

`_layouts/`, `_includes/`, `_data/`, `assets/css/`, `assets/js/`
