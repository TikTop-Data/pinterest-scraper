# How to find the most saved pins

Find the pins of a public board or profile that other people saved most often. The Actor reads a pool of pins, ranks them by saves and returns the top ones.

## When to use it

Use this guide with [Pinterest Scraper](https://apify.com/redfoxscout/pinterest-scraper) when you want to do this job on a schedule or in a script instead of by hand. The repository [README](../README.md) shows how to start the Actor from curl, Python and JavaScript.

## Input

The example input is in [`examples/input.json`](../examples/input.json). These are its fields:

- `urls`: Public Pinterest board, profile or pin URLs, one per line, in any mix, e.g. https://www.pinterest.com/pinterest/official-news/. Profile and pin URLs give the pin URL, saves, repins and comment counts.
- `maxItems`: How many pins to return for each search keyword, board or profile URL, from 1 to 1,000. A single pin URL returns one row. Default 50.

## Steps

1. Put a public board or profile URL in `urls`.
2. Set `sortBy` to `saves` (Most saves first).
3. Set `scanPins` to the number of pins to read before ranking. A larger pool finds more of the top pins and takes more requests.
4. Set `maxItems` to the number of top pins you want per URL.
5. Keyword search rows have no save counts, so use board or profile URLs for this job.

## Output

Each row has more fields than these columns; see `examples/output-sample.json` in the repository for a full row. Three rows from a real run:

| title | saves | boardName | domain | createdAt | url |
|---|---|---|---|---|---|
| Can You Throw Used Batteries in the Trash? Here’s How to Di… | 2 | Home Decor | www.marthastewart.com | 2026-11-11T03:00:14.000Z | https://www.pinterest.com/pin/32088216099812277/ |
| These 2027 Home Trends Are About to Be Everywhere, Accordin… | 1 | Gardening and Plants | www.marthastewart.com | 2026-11-11T02:00:04.000Z | https://www.pinterest.com/pin/32088216099812059/ |
| The 5 Best High-Protein Breads to Eat, According to Nutriti… | 1 | Winter Bucket List | www.marthastewart.com | 2026-11-11T01:00:05.000Z | https://www.pinterest.com/pin/32088216099811972/ |

The sample rows come from the input in ../examples/input.json, which does not set `sortBy`, so they are in Pinterest order, not ranked by saves.

**Price: $2.00 per 1,000 pins.** Failed searches and error rows are free. Apify's free plan ($5 monthly credit) covers about 2,500 pins.

Actor: [Pinterest Scraper on the Apify Store](https://apify.com/redfoxscout/pinterest-scraper). Back to the [repository README](../README.md).
