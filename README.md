# InstaLink Router Domain Source

This repository is the public GitHub Raw source for the active mirror domain.

## File Format

`domain.txt` must contain exactly one domain:

```txt
kkclip.com
```

Rules:

- No `https://`
- No path
- No spaces
- No quotes
- Length 4-60 characters
- Must contain `.`

Good:

```txt
kkclip.com
```

Bad:

```txt
https://kkclip.com/
```

## Raw URL

After pushing this folder as a public GitHub repository, open `domain.txt` on GitHub and click `Raw`.

The URL will look like:

```txt
https://raw.githubusercontent.com/<user>/<repo>/main/domain.txt
```

Put that URL into the backend `.env`:

```env
GITHUB_RAW_URL=https://raw.githubusercontent.com/<user>/<repo>/main/domain.txt
FALLBACK_DOMAIN=kkclip-backup.com
```

Restart the backend after changing `.env`.

## Updating Domain

Edit only `domain.txt`, commit, and push:

```bash
git add domain.txt
git commit -m "Update active domain"
git push
```

The backend caches the domain for `DOMAIN_CACHE_SECONDS`, default `300`, so the change appears within about 5 minutes.
