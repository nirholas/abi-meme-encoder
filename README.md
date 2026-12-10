# ABI Meme Encoder

ABI Meme Encoder is a static browser tool that turns a meme caption and provenance fields into `0x` hex calldata, wraps it in a SHA-256 hashed JSON envelope, and shows the envelope's size against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/abi-meme-encoder/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not do Solidity ABI encoding: there is no function selector and no 32-byte word padding. The `calldata` field is the UTF-8 bytes of your whole input text, written as hex.

## What it does

1. You edit a text box, one `key=value` (or `key: value`) per line. The default is:

   ```
   chainId=8453
   creator=0x0000000000000000000000000000000000000000
   message=first across two execution worlds
   ```

2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, the product slug, the type (`evm`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), your lines as an `evm` object, `calldata` (`0x` plus the hex of the trimmed input text's UTF-8 bytes, key names included), and `solanaEnvelope: "first/1"`. The fields are copied as typed: `chainId` and `creator` are not validated or used for anything.
3. The meter shows the JSON's UTF-8 size (the hex roughly doubles the text), how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `abi-meme-encoder-payload.json`.
5. **Connect wallet** asks an injected EIP-1193 wallet (`window.ethereum`) for accounts and shows the shortened address. If there is none, it falls back to Wallet Standard and labels the button `v1` or `no v1` from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature.

It does not call a contract, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/abi-meme-encoder
cd abi-meme-encoder
npm test          # checks concept.json, app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What does ABI Meme Encoder do?

It converts text into a `0x` hex string and packages it with parsed provenance fields, a content hash and a size meter. The page is `index.html`, `app.js` and `styles.css`, with no dependencies.

### Is this real ABI encoding for a smart contract call?

No. Solidity ABI encoding prepends a 4-byte function selector and pads arguments to 32-byte words. This tool only hex-encodes the UTF-8 bytes of the text you typed. If you need to call a contract, encode the call with a library such as viem or ethers.

### How is the calldata built?

`'0x' + hex(utf8(trimmed input))`. The whole text box is encoded, including the `key=` prefixes and newlines. For the default input the calldata starts `0x636861696e49643d38343533` (`chainId=8453`).

### Is the output deterministic?

The `calldata` and the `contentHash` are: the same text always gives the same values. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs. Lines with no separator are ignored from the `evm` object (they still end up in the calldata), and a repeated key keeps its last value.

### Does it send transactions or sign anything?

No. Connect wallet only requests accounts from an EVM wallet, or connects through Wallet Standard and reads which Solana transaction versions it supports. There is no signing or sending code in the repository.

### Why a Solana byte meter on an EVM tool?

The repo is a Solana transaction v1 experiment (see [docs/PRODUCT.md](docs/PRODUCT.md)), and the envelope carries a `solanaEnvelope: "first/1"` tag. Solana transaction v1 ([SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md)) allows up to 4,096 bytes versus 1,232 for legacy. The meter's 320 and 220 byte overheads are fixed guesses, so treat the result as a rough check.

### Can I use it in production?

Not as a sender or a contract encoder. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

### What is the license?

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/abi-meme-encoder&type=Date)](https://www.star-history.com/#nirholas/abi-meme-encoder&Date)

<!-- three.ws:growth -->
## Support the project

If abi-meme-encoder saves you time, **[star it on GitHub](https://github.com/nirholas/abi-meme-encoder)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=abi-meme-encoder%3A%20Turn%20a%20meme%20caption%20into%200x%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fabi-meme-encoder) · [Share on Bluesky](https://bsky.app/intent/compose?text=abi-meme-encoder%3A%20Turn%20a%20meme%20caption%20into%200x%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fabi-meme-encoder) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fabi-meme-encoder) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fabi-meme-encoder&t=abi-meme-encoder%3A%20Turn%20a%20meme%20caption%20into%200x%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fabi-meme-encoder&title=abi-meme-encoder%3A%20Turn%20a%20meme%20caption%20into%200x%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/abi-meme-encoder` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/abi-meme-encoder/issues) or [start a discussion](https://github.com/nirholas/abi-meme-encoder/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/abi-meme-encoder)](https://github.com/nirholas/abi-meme-encoder/graphs/contributors)

<!-- /three.ws:growth -->
