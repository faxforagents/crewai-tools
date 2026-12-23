# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem.

Write to hello@faxforagents.com with what you found, how to reproduce it and what an attacker could
do with it. We answer within 72 hours and keep you informed until it is fixed.

## Scope

In scope: this repository, the client libraries and tools published by the `faxforagents`
organization, and the `api.faxforagents.com` and `mcp.faxforagents.com` services.

Out of scope: findings that need a compromised machine or a leaked API key you already hold. Also out
of scope: rate limit exhaustion of your own key, and scanner output without a demonstrated impact.

## Handling your API key

Keys look like `ffa_live_...` and `ffa_test_...`. A live API key spends your prepaid wallet.

- Keep keys in environment variables, never in source control.
- The official clients read `FAXFORAGENTS_API_KEY` and send it to `api.faxforagents.com` only.
- Rotate an exposed key at once with `POST /v1/api-keys/{key_id}/rotate`. The old API key keeps working
  for 24 hours so a deploy can catch up, then stops.
- Give an agent a key of its own with the scopes it needs and nothing more. An agent's API key can never
  carry `approval:decide`, `key:admin`, `policy:admin`, `agent:admin`, `billing:write` or
  `webhook:admin`.

## Known advisories without a fix (checked 23 Dec 2026)

- orjson up to 3.13.0, the latest release (GHSA-x24x-6cph-g679 and three others): memory errors in
  `orjson.dumps` and `orjson.loads`. chromadb up to 1.5.9, the latest release (GHSA-36p7-vc44-83pf,
  GHSA-f4j7-r4q5-qw2c, GHSA-2wm9-hf6c-p5cr and GHSA-xph7-9rjv-w5fr): flaws in the Chroma server's
  authorization and code injection. No fixed release exists for either. This package imports neither. Both come
  in through `crewai`: its crew memory and knowledge use chromadb, and chromadb uses orjson. The fax
  tools do not turn those on, so a crew reaches this code only if it enables memory or knowledge itself.
- Pillow 13.0.0, GHSA-rr9w-vmjp-9cg9: a crash in `ImageMath`. Pillow comes in through `pdfplumber` under
  `crewai`, and nothing in the environment imports `ImageMath`.
- On Python 3.10 the lockfile keeps filelock 4.1.0, soupsieve 2.10 and Pillow 12.3.0, which have older
  advisories. Their fixed releases (filelock 4.3.0, soupsieve 3.0.2, Pillow 13.0.0) require Python 3.11.
  This package still supports 3.10. On Python 3.11 and newer the fixed versions are installed.
