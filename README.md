[![make.fun · u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/thanhvu261090/makefun-u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/thanhvu261090/makefun-u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)

# Byte Golf: reverse every line in Node 22

A 100-byte Node 22 program that reads all of stdin as UTF-8 and writes it back with the characters of each line reversed.

## Approach

The whole program is a single expression in `main.ts`:

- `require('fs').readFileSync(0)` reads stdin (file descriptor 0) to EOF; coercing the returned Buffer to a string decodes it as UTF-8.
- `.replace(/[^\n]+/g, ...)` matches each maximal run of non-newline characters, so lines are split only on `\n`. A `\r`, U+2028, or any other character is ordinary line content. Blank lines and a trailing `\n` produce no match and pass through untouched, and a final line without a trailing newline is still matched and reversed.
- For each line, `[...l]` spreads the string into Unicode code points (so astral characters such as emoji stay intact, and combining marks move as their own code points — no grapheme clustering), `.reverse()` reverses them, and a tagged-template `join` rejoins them with no separator.
- `process.stdout.end(...)` writes the result and exits with code 0.

Standard library only, no network, fully deterministic. Empty input produces empty output. Because only `\n` separates lines, CRLF input keeps its `\r` as the last character of the line content, so it ends up first after reversal; the same applies to U+2028/U+2029.

## Run

```sh
printf 'abc\nde\n' | node main.ts
# cba
# ed
```

## Why 100 bytes

Every byte is load-bearing: reading fd 0 avoids naming a path, the
`[^\n]+` match makes `\n` the only separator (so `\r` and U+2028 stay
ordinary content, exactly as specified), and spreading into code points
keeps astral characters intact where a UTF-16-unit reversal would tear
surrogate pairs apart. The template-literal spelling of the UTF-8
coercion costs the same five characters, so the explicit `''+` form
stays for clarity at no extra size.

## License

MIT — see [LICENSE](LICENSE).
