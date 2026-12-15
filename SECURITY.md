# Security policy

## Reporting a problem

Write to **admin@unitorly.com**. We answer within two working days, and at once if user data is at risk. Please do not open a public issue for a security problem.

Useful details: what you found, how to reproduce it, and which address or tool it concerns. Do not access, change or delete data that is not yours, and do not test against other people's accounts.

## How the connector is protected

- Every request to `https://my.unitorly.com/mcp` needs an OAuth access token; without one the endpoint answers 401.
- Every account can only reach its own data; the database enforces this itself.
- Deleting anything needs two calls and a confirmation token that is valid for ten minutes and one item.
- No tool can change a subscription or delete an account.

The details are in [docs/how-it-works.md](docs/how-it-works.md). Machine-readable contact: [https://my.unitorly.com/.well-known/security.txt](https://my.unitorly.com/.well-known/security.txt).
