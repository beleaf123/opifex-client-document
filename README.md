# Opifex client document

The OAuth client document of [Opifex](https://beleaf123.github.io/opifex-client-document/), served by GitHub Pages from the root of `main`.

Some MCP services sign in only apps that publish a client document (OAuth Client ID Metadata Document). When the owner presses Sign in on such a server, Opifex sends `https://beleaf123.github.io/opifex-client-document/client.json` as its client id, and the service reads this file.

- `client.json` is the document. Its `client_id` must stay exactly the address it is served at, and the same address is set in Opifex (`src/core/mcp/auth/opifex-client.ts`).
- `redirect_uris` holds the loopback address Opifex listens on during sign-in; services allow any port on it.
- The document has no secrets: Opifex is a public client that signs in with PKCE.
- `index.html` and `logo.png` are what services show as the app's page and logo.
