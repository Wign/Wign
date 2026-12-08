# TODO

- [ ] **Lock down prod MySQL** — set prod `.env` `DB_HOST=127.0.0.1`, firewall port 3306 to localhost in Forge, then rotate the `forge` DB password (old one is exposed).
- [ ] **Fix old S3 links in `signs`** — ~5,900 rows have `video_url`, `thumbnail_url` and `small_thumbnail_url` as `https://s3.amazonaws.com/wign/...`; S3 now answers that path style with a `PermanentRedirect` error. Rewrite to `https://wign.s3.amazonaws.com/...` with `UPDATE ... REPLACE()` on the three columns. Take a DB dump first. Affects the thumbnail on the flag-sign page and links in the public API; the sign-page player loads from CameraTag by uuid and is not affected.
- [ ] **Make local `.env` safe** — set `DB_HOST=db` + `APP_ENV=local` so dev tooling can never reach production again.
