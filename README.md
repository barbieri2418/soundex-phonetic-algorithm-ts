# soundex-phonetic-algorithm-ts

A zero-dependency TypeScript/JavaScript (ESM) library that computes the four-character Soundex phonetic code for a word, matching similar-sounding English names.

## Usage

```js
import { soundex, soundexCode } from './src/index.js';

soundex('Robert');    // 'R163'
soundex('Rupert');    // 'R163'
soundexCode('Ashcraft'); // 'A261'
```

Both functions are exported from `src/index.js`. `soundexCode` is the primary implementation; `soundex` is an alias for convenience.

## Why this library exists

Soundex is a classic algorithm for indexing names by sound, used in genealogy and record linkage. Many implementations get the edge cases wrong: they mishandle the first letter, collapse codes across vowels incorrectly, or fail on non-alphabetic input. This library implements the standard American Soundex rules with careful handling of those cases, and it has no dependencies so it runs anywhere ECMAScript modules are supported.

The trade-off: we treat `y` as a vowel for the purpose of resetting the collapse rule, which is the common interpretation for English names. Some variants encode `y` as a consonant; if you need that, you would have to modify the `VOWELS` set.

## Awkward edge

The first letter is always kept, even if it has a code that would otherwise be collapsed with a following letter. For example, `Pfister` becomes `P236`, not `P236` with the `P` dropped. This matches the standard and is the most common source of confusion.

## API

### `soundex(word: string): string`

Returns the four-character Soundex code for `word`. Returns an empty string for empty or non-alphabetic input, or for non-string input.

### `soundexCode(word: string): string`

Alias for `soundex`.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

