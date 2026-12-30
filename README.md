# האתר של בית חולים שדה X

**לראות את האתר: https://ayabenron-spec.github.io/field-hospital-x-new/**

האתר כולו נמצא בתיקייה `site`.

---

# Field Hospital X website

The whole site is in `site/`, as normal files. No build step. Cloudflare Pages serves that folder.

- Commit normal files only, never zip files, and only inside `site/`. Push to `main`.
- Never delete or rename `site/_redirects`, `site/_headers` or anything under `site/wp-content/uploads/`.
- No `noindex` tag in the HTML files. The checking copy at github.io gets one when it is built (`.github/workflows/site.yml`).
- Please do not change texts, pictures or design. If something does not work, write to Aya.
