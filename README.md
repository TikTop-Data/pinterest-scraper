# Pinterest Scraper: examples for the Apify Actor

Pinterest Scraper is an Apify Actor that returns Pinterest pins by keyword, board or profile. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $2.00 per 1,000 pins.** Failed searches and error rows are free. Apify's free plan ($5 monthly credit) covers about 2,500 pins.

The Actor runs on Apify: [Pinterest Scraper on the Apify Store](https://apify.com/redfoxscout/pinterest-scraper). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`.

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| description | reactionCount | createdAt | imageUrl |
|---|---|---|---|
| The defiant spirit of Brasilian fun meets Mercurial’s light… | 0 | 2026-12-03T21:00:40.000Z | https://i.pinimg.com/originals/2b/77/b8/2b77b8b470956e33c78… |
| Ballers reimagine the future of football. Soccer styling th… | 1 | 2026-11-25T17:03:09.000Z | https://i.pinimg.com/originals/4f/3b/42/4f3b42492d608851019… |
| Everyone wears sweats. The best wear Studio Fleece. | 4 | 2026-11-19T20:22:32.000Z | https://i.pinimg.com/originals/71/f8/f9/71f8f97bee94544d819… |

## Example input

`examples/input.json`:

```json
{
  "urls": [
    "https://www.pinterest.com/nike/"
  ],
  "maxItems": 15
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~pinterest-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.pinterest.com/nike/"], "maxItems": 15}'
```

The call waits for the run to finish and returns the rows as JSON. For long runs start the Actor with `/runs` instead and read the dataset afterwards.

## Run it with the Python client

```bash
pip install apify-client
python examples/run.py
```

`examples/run.py` reads the token from `APIFY_TOKEN`, runs the Actor on `examples/input.json` and prints the first three rows.

## Run it with the JavaScript client

```bash
npm install apify-client
node examples/run.js
```

`examples/run.js` does the same in Node.js.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
