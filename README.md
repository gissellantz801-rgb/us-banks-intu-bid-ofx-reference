# 2026 US Banks QuickBooks INTU.BID & OFX 1.02 Reference Table

An open, maintainer-verified technical reference for bookkeepers, accountants, and developers working with **QuickBooks WebConnect (`.qbo`)**, **OFX 1.02 SGML (`.ofx` / `.qfx`)**, legacy **Quicken `.qif`**, and **SWIFT MT940** bank statement imports.

## Verified US Bank `INTU.BID` Codes (QuickBooks WebConnect)

QuickBooks Desktop validates the `<INTU.BID>` tag inside every `.qbo` file against its local `fidir.txt` financial institution directory. Using an invalid or discontinued BID is one of the most common causes of **QuickBooks Error OL-222** and bank verification failures.

| Institution | `INTU.BID` | `FID` | `ORG` | Default Account Type | Import Notes |
|---|---:|---:|---|---|---|
| **Wells Fargo** *(Universal Fallback)* | `3000` | `3000` | `WF` | `CHECKING` | Widely accepted universal fallback BID across QuickBooks Desktop & Online |
| **JPMorgan Chase** | `10898` | `10898` | `B1` | `CHECKING` / `CREDITCARD` | Use `<CREDITCARDMSGSRSV1>` for Chase Ink / Sapphire |
| **Bank of America** | `5959` | `5959` | `BOFA` | `CHECKING` | Standard Checking / Business Advantage WebConnect ID |
| **Citibank** | `24909` | `24909` | `Citigroup` | `CHECKING` | Works for Citi banking and card feeds (set Credit Card wrapper for cards) |
| **American Express** | `3101` | `3101` | `AMEX` | `CREDITCARD` | Amex CSV/PDFs often show purchases as positive; invert signs for QBO |
| **Capital One** | `10098` | `10098` | `Capital One` | `CREDITCARD` | Check charge/payment sign polarity before import |
| **U.S. Bank** | `3000` | `3000` | `US Bank` | `CHECKING` | Universal fallback `3000` for maximum `fidir.txt` compatibility |
| **PNC Bank** | `3000` | `3000` | `PNC Bank` | `CHECKING` | Universal fallback `3000` (override with regional BID if required) |
| **Mercury** | `3000` | `3000` | `Mercury` | `CHECKING` | Maps cleanly to QuickBooks Checking via universal BID `3000` |
| **Relay Financial** | `3000` | `3000` | `Relay` | `CHECKING` | Maps cleanly to QuickBooks Checking via universal BID `3000` |
| **Generic Regional Bank / Credit Union** | `3000` | `3000` | `BANK` | `CHECKING` | Safe fallback when a local credit union lacks active WebConnect listing |

---

## OFX 1.02 SGML QuickBooks Compliance Checklist (Avoiding OL-222)

1. **Strict OFX 1.02 Header**: Include `OFXHEADER:100`, `DATA:OFXSGML`, `VERSION:102`, `ENCODING:USASCII`, and `CHARSET:1252` with a blank line before `<OFX>`.
2. **Payee `<NAME>` Sanitization (≤ 32 chars)**: QuickBooks Desktop strictly limits `<NAME>` to 32 ASCII characters and frequently throws **OL-222** on raw `&`, `<`, `>`, or non-ASCII symbols. Replace `&` with `and` and keep full text in `<MEMO>` (up to 255 chars).
3. **Bank vs. Credit Card Wrapper**:
   - Checking / Savings must use `<BANKMSGSRSV1>` → `<STMTTRNRS>` → `<STMTRS>` → `<BANKACCTFROM>`.
   - Credit Cards (Amex, Chase Ink, Capital One) must use `<CREDITCARDMSGSRSV1>` → `<CCSTMTTRNRS>` → `<CCSTMTRS>` → `<CCACCTFROM>` with purchases negative (`-`) and payments/refunds positive (`+`).
4. **Deterministic Unique `<FITID>`**: Every `<STMTTRN>` needs a unique, stable `<FITID>`. Append an occurrence sequence suffix (`-01`, `-02`) when two identical transactions post on the same day so QuickBooks imports both without breaking duplicate protection on re-imports.
5. **Pre-Import Balance Check**: Always verify `Opening Balance + Credits - Debits = Closing Balance` (`$0.00` variance) before importing to catch dropped PDF rows or subtotal noise.

---

## 100% Browser-Local Converter Tools (Zero File Uploads)

If you want to parse native bank statements locally in browser memory without uploading client financial documents to a cloud server:

- **PDF Bank Statement to QuickBooks (`.qbo`)**: https://clearqbo.com/pdf-to-qbo
- **CSV / Excel to QuickBooks (`.qbo`)**: https://clearqbo.com/csv-to-qbo
- **Credit Card Statement to `.qbo` (One-Click Sign Flip)**: https://clearqbo.com/credit-card-statement-to-qbo
- **PayPal / Stripe / Shopify CSV to `.qbo`**: https://clearqbo.com/paypal-csv-to-qbo | https://clearqbo.com/stripe-csv-to-qbo
- **Quicken `.qif` & European SWIFT MT940 Converters**: https://clearqbo.com/qif-to-qbo | https://clearqbo.com/mt940-to-csv

*(Includes a free, no-login preview of the first 10 rows + trial balance reconciliation + free 5-row sample `.qbo`/`.ofx` download to test import cleanly in QuickBooks.)*

## Contributions

Found an updated `fidir.txt` `INTU.BID` for a US regional bank or credit union? Open an Issue or Pull Request to keep this 2026 reference table accurate for the bookkeeping community.
