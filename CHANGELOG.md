# Changelog

## Unreleased

- Python 3.10 is no longer supported, nor 3.11 before 3.11.5. `requires-python` is `>=3.11.5,<3.14`. Python
  3.10 reached end of life in October 2026. The security fixes in Pillow 13 and filelock 4.3 need Python
  3.11, and those in soupsieve 3.0.2 need 3.11.5.
- The lock no longer keeps older Pillow, filelock and soupsieve for older Pythons. CI tests 3.11 and 3.13.

## 0.3.0, 2026-12-15

The package has the 18 tools of the hosted MCP server at API 1.24.24. It had 17.

- Added `GetFaxReceiptTool`: the receipt of an ended fax, read through the SDK's `faxes.get_receipt`. Before the fax ends the API answers `conflict`.
- A receipt of a fax paid by card leaves out the card's brand and last four digits and the payer's address.
- Every `*_micro` amount in `data` has a `*_usd` twin with the exact dollar amount, as the hosted server writes it.
- With a test key, `get_fax_balance` returns `top_up_url` as null. Test credit cannot be bought.
- `list_faxes` takes `created_after` and `created_before`.
- `tool-definitions.json` is the one of faxforagents/mcp 0.6.0. `request_card_payment` is marked destructive, and every input schema forbids other keys.
- The local guide names the receipt, the dollar twins and the test wallet.
- The README says 0.2.0 is on PyPI. It still said the package was not published.

## 0.2.0, 2026-11-14

The package has the 17 tools of the hosted MCP server at API 1.20.3. It had 15. Publication is pending.

- Added `RequestCardPaymentTool`: a person pays for one quoted fax by card, with no wallet balance.
- It returns a payment link in `status_url`. It takes no card details and cannot pay.
- Added `GetCardPaymentStatusTool`: the order, its next step, and the fax once it was released.
- Both results leave out the order's status token, the payer's email address and the card's brand and last four digits.
- A live card order requires `approval_id`, the same rule this package applies to live sends.
- `quote_fax` takes `quality`, `sender_name`, `from_number` and `delete_after_send`.
- `list_faxes` takes `idempotency_key` as a filter.
- The local guide has the sections `one_time` and `going_live`.
- Tool descriptions and annotations follow the hosted server. `cancel_fax` is now marked idempotent.

The SDK dependency is `faxforagents>=0.11.2,<0.12`, so this release needs SDK 0.11.2 or a later 0.11 release.
0.1.0 accepted only SDK versions below 0.3, which shut out the current SDK.
SDK 0.11.2 has every call and argument the tools use.
If an older SDK is installed anyway, those calls answer `sdk_upgrade_required` and send no request.
The tests pass against SDK 0.11.2, and the lock file uses it.

## 0.1.0, 2026-11-04

Prepared the first CrewAI AMP package. Publication is pending.

- Added 15 canonical tools with Pydantic input schemas.
- Required caller idempotency keys for mutations and approval IDs for live sends.
- Added sandbox credential checks and untrusted result marking.
- Added fake SDK tests, an offline CrewAI example test, and AMP submission instructions.

The implementation adapts the earlier CrewAI branch and the LangChain package's current SDK boundaries.
