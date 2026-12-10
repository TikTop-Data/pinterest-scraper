# Pinterest Scraper: examples for the Apify Actor

Pinterest Scraper is an Apify Actor that returns Pinterest pins by keyword, board or profile. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $2.00 per 1,000 pins.** Failed searches and error rows are free. Apify's free plan ($5 monthly credit) covers about 2,500 pins.

The Actor runs on Apify: [Pinterest Scraper on the Apify Store](https://apify.com/redfoxscout/pinterest-scraper). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`. An example with ready-made input: [pinterest-board-pins-export](https://apify.com/redfoxscout/pinterest-scraper/examples/pinterest-board-pins-export).

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| description | reactionCount | createdAt | imageUrl |
|---|---|---|---|
| Can household batteries go in the garbage? Waste experts sh… | 6 | 2026-11-11T03:00:14.000Z | https://i.pinimg.com/originals/f1/06/d7/f106d7330a2f7a58734… |
| The real estate marketplace just released its 2027 Home Tre… | 0 | 2026-11-11T02:00:04.000Z | https://i.pinimg.com/originals/d4/c6/34/d4c634c1691a45333bf… |
| High-protein breads are filling, nutritious, and perfect fo… | 1 | 2026-11-11T01:00:05.000Z | https://i.pinimg.com/originals/86/5b/be/865bbea60c95c71da2e… |

## Example input

`examples/input.json`:

```json
{
  "urls": [
    "https://www.pinterest.com/marthastewart/"
  ],
  "maxItems": 15
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~pinterest-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.pinterest.com/marthastewart/"], "maxItems": 15}'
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

## Guides

- [How to find the most saved pins](docs/how-to-find-the-most-saved-pins.md): Find the pins of a public board or profile that other people saved most often. The Actor reads a pool of pins, ranks them by saves and returns the top ones.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `docs/how-to-find-the-most-saved-pins.md`: the guide.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
