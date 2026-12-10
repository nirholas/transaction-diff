# Transaction Diff

Transaction Diff (the `transaction-diff` repository) is a static browser tool that wraps transaction resource numbers you type (payload bytes, accounts, instructions, compute units, loaded-account bytes, priority fee) in a SHA-256 hashed JSON envelope with a fixed Solana transaction v1 `transactionConfig` block, and shows the envelope's size against the 4,096-byte v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/transaction-diff/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it diffs nothing. It does not read a transaction, compare legacy, v0 and v1 plans, or compare any two inputs: there is one text box and one JSON output, and nothing in the code models v0 (the word appears only in the unused product tagline). The legacy figure in the meter is the same JSON size divided by 1,232 with a fixed 220-byte allowance, not a second plan. Numbers such as `payloadBytes=2800` are echoed into the JSON as text and never used in a calculation.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   payloadBytes=2800
   accounts=18
   instructions=7
   computeUnits=220000
   loadedAccountBytes=48000
   priorityFeeLamports=5000
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`tooling`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as an `inputs` object, your trimmed text as `source`, and a fixed `transactionConfig` block (`computeUnitLimit` and `loadedAccountsDataSizeLimit` set to the string "simulate", `priorityFeeLamports` 5000). The block does not change with your input.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `transaction-diff-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not compare or diff transactions or plans, decode a transaction, model v0 or address lookup tables, simulate, sign, or send anything. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/transaction-diff
cd transaction-diff
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Transaction Diff?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that turns a few resource numbers into a hashed JSON envelope with a constant v1 `transactionConfig` block and shows its byte size against the v1 and legacy limits.

### Does it compare legacy, v0 and v1 transactions field by field?

No. The original tagline describes that idea, but the code takes one block of text and produces one JSON object. It never parses a transaction, builds a second version of anything or reports a field-level difference, and it has no model of v0 at all.

### What does the legacy comparison in the meter mean?

It is arithmetic on the size of the generated JSON: v1 count is the size plus 320 bytes in 4,096-byte units, legacy count is the size plus 220 bytes in 1,232-byte units, and the third figure is the difference. It says how many transactions that text would need under each limit, not how a real transaction would diff.

### Are the numbers I enter (accounts, compute units) used?

No. `transactionConfig` is constant: `computeUnitLimit` and `loadedAccountsDataSizeLimit` are the string "simulate" and `priorityFeeLamports` is 5000. Your lines appear only under `inputs` as text and change the hash and the size by a few characters.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `inputs` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/transaction-diff&type=Date)](https://www.star-history.com/#nirholas/transaction-diff&Date)

<!-- three.ws:growth -->
## Support the project

If transaction-diff saves you time, **[star it on GitHub](https://github.com/nirholas/transaction-diff)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=transaction-diff%3A%20Wrap%20transaction%20resource%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftransaction-diff) · [Share on Bluesky](https://bsky.app/intent/compose?text=transaction-diff%3A%20Wrap%20transaction%20resource%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ftransaction-diff) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftransaction-diff) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftransaction-diff&t=transaction-diff%3A%20Wrap%20transaction%20resource%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftransaction-diff&title=transaction-diff%3A%20Wrap%20transaction%20resource%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/transaction-diff` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/transaction-diff/issues) or [start a discussion](https://github.com/nirholas/transaction-diff/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/transaction-diff)](https://github.com/nirholas/transaction-diff/graphs/contributors)

<!-- /three.ws:growth -->
