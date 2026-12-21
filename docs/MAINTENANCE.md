# Maintenance

## Scope

This repository contains static legal pages for Exeland Lab. Keep the site free of dependencies, trackers, analytics, cookies, external fonts, and build tooling unless a separate approved requirement justifies a change.

## Directory structure

- `index.html`: public landing page.
- `assets/css/style.css`: shared styles.
- `assets/`: shared images and static resources.
- `apps/<application>/`: one directory per application.
- `docs/`: maintenance and process documentation.

## Add an application

1. Create `apps/<application-slug>/`.
2. Add `index.html`, and add language-specific pages as needed.
3. Add navigation links from the root landing page.
4. Clearly mark unapproved content as `DRAFT` or `ПРОЕКТ`.
5. Replace no more than reviewed, approved document text.
6. Test the pages on a local server and through GitHub Pages.

## Update a legal document

1. Obtain a technical and legal review that confirms the data practices.
2. Update both language versions coherently.
3. Set the effective date and verify developer/contact details.
4. Remove DRAFT labels only after approval.
5. Commit a reviewable source diff and preserve historical context.
6. Verify that the public URLs still resolve.

Do not publish unverified collection, sharing, retention, permission, or security statements.

## Permanent URLs

GitHub Pages URLs are public interface contracts. Do not rename existing document paths or application directories. If relocation becomes unavoidable, keep the old URL and add a static redirect page or equivalent forwarding page.

McLighting paths:

- `/apps/mclighting/`
- `/apps/mclighting/privacy-en.html`
- `/apps/mclighting/privacy-ru.html`

## GitHub Pages

Pages must be configured from the `main` branch and the repository root. `.nojekyll` prevents Jekyll from processing static files.

After pushing to `main`, allow GitHub Pages deployment to complete. Verify the HTTPS URL rather than a repository-relative or HTTP URL.

## Publication check

1. Open the main page and every language page without authentication.
2. Confirm HTTP status 200 for all public URLs.
3. Check that stylesheet, logo, anchors, and language links work.
4. Test at 320 px width and with keyboard navigation.
5. Inspect page source or browser requests and confirm no cookies, trackers, analytics, or third-party font requests.
6. Confirm DRAFT labels remain until approval.
