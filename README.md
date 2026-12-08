# nodejs-edf-tempo

Get the **EDF Tempo** day color (🔵 blue, ⚪ white, 🔴 red) for today, tomorrow or any date, from Node.js.

[Tempo](https://particulier.edf.fr/fr/accueil/gestion-contrat/options/tempo.html) is an EDF electricity pricing option where the price per kWh depends on the color of the day. This library calls EDF's public calendar API so you can automate things around it: notifications, home automation, smart charging, etc.

- Zero dependencies (native `fetch`)
- Dates computed in the `Europe/Paris` timezone, whatever the host timezone
- Automatic retries with a per-request timeout
- Clear distinction between "not published yet" and "API failure"

## Installation

Requires **Node.js 18 or later**.

```bash
npm install github:Batoch/nodejs-edf-tempo
```

## Quick start

```js
const { getdaycolor, getday } = require('edf-tempo');

const today = await getdaycolor();
const tomorrow = await getdaycolor(getday(1));

console.log(`Today: ${today}, tomorrow: ${tomorrow}`);
// Today: TEMPO_BLEU, tomorrow: TEMPO_ROUGE
```

## API

### `getdaycolor(day?, options?)` → `Promise<string>`

Returns the Tempo color of `day`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `day` | `string` | `getday()` (today) | Date in `YYYY-MM-DD` format |
| `options.retries` | `number` | `10` | Maximum number of attempts |
| `options.retryDelay` | `number` | `10000` | Wait between attempts, in ms |
| `options.timeout` | `number` | `10000` | Maximum duration of each request, in ms |
| `options.onError` | `(error, attempt) => void` | — | Called after each failed attempt (useful for logging) |

**Return values:**

| Value | Meaning |
| --- | --- |
| `'TEMPO_BLEU'` | Blue day: cheapest rate |
| `'TEMPO_BLANC'` | White day: intermediate rate |
| `'TEMPO_ROUGE'` | Red day: most expensive rate |
| `'TEMPO_UNKNOWN'` | The day is not in the calendar yet (e.g. tomorrow before EDF publishes it, usually around 11 a.m. Paris time) |

**Errors:** if every attempt fails, the promise rejects with an `Error` whose `cause` is the last underlying error.

### `getday(daysToAdd?, yearsToAdd?)` → `string`

Returns a `YYYY-MM-DD` date relative to today in the `Europe/Paris` timezone.

```js
getday();      // today
getday(1);     // tomorrow
getday(-1);    // yesterday
getday(0, -1); // same day last year
```

### `UNKNOWN`

The `'TEMPO_UNKNOWN'` constant, handy for comparisons.

## Example: error handling and logging

```js
const { getdaycolor, getday, UNKNOWN } = require('edf-tempo');

try {
  const color = await getdaycolor(getday(1), {
    retries: 3,
    retryDelay: 5000,
    timeout: 10000,
    onError: (err, attempt) => console.warn(`Attempt ${attempt} failed:`, err.message),
  });

  if (color === UNKNOWN) {
    console.log('Tomorrow\'s color is not published yet, try again later.');
  } else if (color === 'TEMPO_ROUGE') {
    console.log('Red day tomorrow: reduce consumption!');
  }
} catch (err) {
  console.error('EDF Tempo API unavailable:', err.message, err.cause);
}
```

## Upgrading from 1.x

Version 2.0.0 contains breaking changes:

- `TEMPO_UNKNOW` is renamed to `TEMPO_UNKNOWN` (exported as `UNKNOWN`).
- When the API fails, `getdaycolor` now **throws** instead of returning the unknown value. `TEMPO_UNKNOWN` only means the day is not (yet) in the calendar.
- No more console output: use the `onError` option for logging.

## Development

```bash
npm test
```

Tests use the built-in `node:test` runner and mock `fetch`, so they don't call the real API.

## Disclaimer

This project is not affiliated with or endorsed by EDF. It relies on an undocumented public API that may change or stop working without notice.

## License

[GPL-3.0](LICENSE)
