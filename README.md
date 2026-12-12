# sqids-emela

[Sqids](https://sqids.org) for [Emela](https://emela.dev): short, unique, URL-safe IDs from numbers, and back.

- Gives the same IDs as the other Sqids implementations (it passes the test suite of [sqids-spec](https://github.com/sqids/sqids-spec))
- Custom alphabet, minimum length and blocklist
- Works on every target: `js`, `native` and `wasm`

Sqids is not encryption. Anyone can decode an ID, so do not put secrets in it.

## Install

```toml
[dependencies]
"github.com/Allianaab2m/sqids-emela" = "v0.1.0" # x-release-please-version
```

The root module is `Sqids`.

## Usage

```emela
import Sqids.{DEFAULT, DEFAULT_OPTIONS, Options}
import Std.Console.{Console, SystemConsole}

fn main() {
  with SystemConsole {
    console <- Console
    id = DEFAULT.encode([1, 2, 3])
    console.print_line(id)                      # "86Rf07"
    console.print_line(inspect(DEFAULT.decode(id))) # [1, 2, 3]

    padded = Sqids.new(Options(min_length: 10, ..DEFAULT_OPTIONS))
    console.print_line(padded.encode([1, 2, 3])) # "86Rf07xd4z"

    hex = Sqids.new(Options(alphabet: "0123456789abcdef", ..DEFAULT_OPTIONS))
    console.print_line(hex.encode([1, 2, 3]))    # "489158"
  }
}
```

## API

| Declaration | Signature | Description |
|---|---|---|
| `DEFAULT` | `Sqids` | The encoder with `DEFAULT_OPTIONS` |
| `new` | `(options: Options) -> Sqids fails InvalidAlphabet \| InvalidMinLength` | An encoder with your own options |
| `encode` | `(s: Sqids, numbers: List[Int64]) -> String fails InvalidNumber \| MaxAttemptsReached` | The ID of `numbers`. `[]` gives `""` |
| `decode` | `(s: Sqids, id: String) -> List[Int64]` | The numbers of `id` |
| `Options` | `type Options(alphabet: String, min_length: Int, blocklist: List[String])` | What `new` takes |
| `DEFAULT_OPTIONS` | `Options` | `DEFAULT_ALPHABET`, `min_length` 0, `DEFAULT_BLOCKLIST` |
| `DEFAULT_ALPHABET` | `String` | `a-z`, `A-Z`, `0-9` |
| `DEFAULT_BLOCKLIST` | `List[String]` | The 560 words of sqids-spec |
| `MAX_VALUE` | `Int64` | 2^63 - 1, the largest number `encode` takes |
| `MIN_ALPHABET_LENGTH` / `MIN_LENGTH_LIMIT` | `Int` | 3 / 255 |

Constants are used through an import (`import Sqids.{DEFAULT}`); `Sqids.DEFAULT` is not valid Emela.

Errors:

- `InvalidAlphabet(reason:)`: a non-ASCII character, fewer than 3 characters, or a repeated character
- `InvalidMinLength(min_length:)`: outside 0 to 255
- `InvalidNumber(number:)`: a negative number
- `MaxAttemptsReached`: every candidate ID contains a blocked word. Only a blocklist made for that can cause it

`decode` returns `[]` for `""`, for an ID with a character outside the alphabet, and for an ID whose number does not fit in `Int64`. Any string of the alphabet decodes to something; if only canonical IDs are acceptable, check that `encode(decode(id)) == id`.

### The blocklist

A blocked word is compared without regard to ASCII case. Words of fewer than 3 characters, and words with a character outside the alphabet, are dropped in `new`. When an ID contains a blocked word, the next candidate ID is tried:

- A word or an ID of 3 characters or fewer matches only the whole ID
- A word with a digit (leet speak) matches only at the start or the end
- Any other word matches anywhere

### Differences from sqids-spec

- Numbers are `Int64`, so the largest is 2^63 - 1 (JavaScript stops at 2^53 - 1, Go at 2^64 - 1). This moves to `UInt64` once Emela releases it
- Only ASCII letters are folded to lowercase in the blocklist; JavaScript's `toLowerCase` also folds a few non-ASCII ones (such as the Kelvin sign) into ASCII

## Testing

```sh
emela test                 # js
emela test --target native
emela test --target wasm
```

## Releasing

Commits follow Conventional Commits. Every push to main updates a release PR (release-please); merging it bumps `Pome.toml`, tags `vX.Y.Z` and publishes a GitHub Release. In 0.x, `feat!:` and `fix!:` bump the minor version, and `feat:` and `fix:` the patch version.

## License

MIT
