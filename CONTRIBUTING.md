# Contributing

Pull requests welcome for:

- New skills exposing additional RolesAPI endpoints (async search, batch enrichment, webhooks)
- Bug fixes in existing scripts
- Additional language ports (Node, Go, Rust)
- Documentation improvements

## Ground rules

- Skills must remain dependency-free. Use only the Python standard library (`urllib`, `json`, `os`, `argparse`).
- Never commit credentials. The `ROLESAPI_KEY` environment variable is the only auth surface.
- Match the existing script contract: pretty JSON to stdout on success, error message to stderr and a nonzero exit code on failure.
- Retry once on 429 honoring `Retry-After`. Never retry other 4xx responses.
- Only document endpoints and fields that exist in <https://rolesapi.com/openapi.json>.

## Local development

```bash
git clone https://github.com/nikhonit/indeed-skills.git
cd indeed-skills
export ROLESAPI_KEY=rk_live_...
python3 skills/indeed-search/scripts/search_listings.py "nurse" "Chicago, IL"
```

## License

By contributing you agree that your contributions are licensed under the [MIT No Attribution](LICENSE) license.
