# one-time-secret

One-time secrets for [默·Tacet](https://tacet.ink) (Tacet): read-once,
zero-knowledge secret sharing pages, published here for verification.
There are two pages: *send a secret* (`/secret`) and *request a
secret* (`/sreq`, published 2026-10-28).

## What is in this repo

| File | What it is |
| --- | --- |
| `secret.html` | The page itself, byte-identical to the deployed `tacet.ink/secret`. Single file, all CSS and JS inline. |
| `sreq.html` | The *request a secret* page, byte-identical to the deployed `tacet.ink/sreq`. Single file, all CSS and JS inline. |
| `SHA256SUMS` | SHA-256 manifest for the distributed files, in standard `sha256sum` format. |
| `LICENSE` | MIT. |

Both pages are **as-deployed copies**: they were ingested from the
production tree with zero modification, so the SHA-256 values recorded
here are the hashes of what actually ships.

## How it works

- **Read-once.** A secret link is a one-time voucher: the first
  retrieval burns the secret. Opening the link again (or a second
  copy of it) cannot recover it.
- **Zero-knowledge server.** The secret is encrypted in the browser
  (AES-GCM-256, WebCrypto) before it goes anywhere. The server stores
  ciphertext and link metadata only; it never sees plaintext.
- **The link alone is not enough.** The decryption key lives in the
  URL fragment (the `#` part), which browsers never send to the
  server. A person holding only the link cannot open the secret
  without the key that accompanied it.

The second page, *request a secret* (`/sreq`), works in the other
direction: someone who needs a secret sends a fill-in link to the person
who holds it. That person types the secret into the page, which encrypts
it in their browser with the requester's public key, so the server only
ever handles ciphertext. Check `sreq.html` the same way as `secret.html`
(see Verification). To check the pages tacet.ink is serving right now
against this manifest, run `npx -y @tacet-ink/journal-cli verify`.

Live instances: [tacet.ink/secret](https://tacet.ink/secret) and
[tacet.ink/sreq](https://tacet.ink/sreq).

## Verification

The manifest covers the distributed files with standard two-column
`sha256sum` format:

```sh
sha256sum -c SHA256SUMS
```

To verify the file as GitHub actually serves it:

```sh
curl -fsSL https://raw.githubusercontent.com/tacet-ink/one-time-secret/main/secret.html \
  | sha256sum
```

and compare the value against the `secret.html` line in `SHA256SUMS`.

**Honest boundary.** These are top-level pages: their inline scripts are
part of each page, and neither page ships **SRI** (subresource
integrity) on any external subresource. The SHA-256 manifest therefore
verifies the page bytes as distributed; it does not verify anything
beyond them.

## Built on

The cryptographic primitives both pages use live in the public
[journal-core](https://github.com/tacet-ink/journal-core) repository.

## License

MIT. See [LICENSE](./LICENSE).

## Trademark

"默·Tacet" and the Tacet name and logo are not licensed under MIT; forks and derivatives must not present themselves as Tacet.
