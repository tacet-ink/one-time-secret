# one-time-secret

One-time secrets for [默·Tacet](https://tacet.ink) (Tacet): read-once,
zero-knowledge secret sharing pages, published here for verification.
The family has two pages: *send a secret* (`/secret`) and *request a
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
direction: the recipient opens a fill-in link, enters the secret, and
the page encrypts it in their browser against a public key, so the
server only ever handles ciphertext. Verify it the same way:
`sha256sum -c SHA256SUMS` after a fresh clone, or curl the raw
`sreq.html` from GitHub and compare the value against its line in the
manifest.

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

**Honest boundary.** This is a top-level page: its inline scripts are
part of the page itself, and the page ships **no SRI** (subresource
integrity) on any external subresource. The SHA-256 manifest therefore
verifies the page bytes as distributed; it does not verify anything
beyond them.

## Both pages

The *request a secret* page is in this repo as `sreq.html` (published
2026-10-28). Both pages are kept byte-identical to their deployed
forms, and the cryptographic primitives the family is built on live in
the public [journal-core](https://github.com/tacet-ink/journal-core)
repository.

## License

MIT. See [LICENSE](./LICENSE).

## Trademark

"默·Tacet" and the Tacet name and logo are not licensed under MIT; forks and derivatives must not present themselves as Tacet.
