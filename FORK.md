# Fork notes (branch `es`)

This fork adds, on top of upstream `main`:

- Spanish (Spain) UI and AI descriptions, from Anyesh/wardrowbe#316 plus the keys added since.
- `AI_TEXT_TEMPERATURE`: sampling temperature for outfit suggestions and pairings. Default `0.4`,
  as upstream. Set it to `none` to leave it out of the request, which recent Claude models need.
- `.github/workflows/fork-images.yml`: on every push to `es`, runs the frontend checks and
  publishes amd64 images:
  - `ghcr.io/arnaupool/wardrowbe:backend-es`
  - `ghcr.io/arnaupool/wardrowbe:frontend-es`

## Using the images

In `docker-compose.prod.yml`, replace `ghcr.io/anyesh/wardrowbe:backend-latest` and
`ghcr.io/anyesh/wardrowbe:frontend-latest` with the two tags above.

## OpenRouter

```env
AI_BASE_URL=https://openrouter.ai/api/v1
AI_API_KEY=sk-or-...
AI_VISION_MODEL=<a vision model id from openrouter.ai/models>
AI_TEXT_MODEL=<a text model id>
# Only for models that reject temperatures below 1 (recent Claude models):
AI_TEXT_TEMPERATURE=none
```

## Updating from upstream

```bash
git fetch upstream
git checkout es
git merge upstream/main
cd frontend && npm run i18n:check   # lists any new keys missing in es
```
