# Miaodui Pure-Compute MCP — Free n8n, Make & MCP Templates

Ready-to-import automation blueprints and MCP configurations for **zero-scraping, 100% deterministic pure-compute Apify Actors**.

- **Interactive Browser Playground (No Login Required)**: [https://mcp.miaodui.workers.dev/](https://mcp.miaodui.workers.dev/)
- **Actor 1 — Structured Invoice & PO Deterministic Validator v1.1 (`$0.004 / invoice`)**: [Apify Store](https://apify.com/snowy_divide_r1t/structured-invoice-line-validator) (`snowy_divide_r1t/structured-invoice-line-validator`)
- **Actor 2 — RAG Table-Aware Markdown & HTML Chunker (`$0.002 / document`)**: [Apify Store](https://apify.com/snowy_divide_r1t/rag-table-aware-chunker) (`snowy_divide_r1t/rag-table-aware-chunker`)

---

## What's New in v1.1 (Accounting Safety Upgrade)

Based on real-world n8n community feedback on the **"1 equation, 3 unknowns"** problem (`qty × unit_price = line_total`), Actor 1 and our n8n template now enforce:
- **`autoCorrectPolicy: "single_field_only"` (default)**: Only authorizes automatic ERP writes (`safeToAutoWriteErp: true`) when fixing **one single field** uniquely reconciles the entire invoice. Multi-field or ambiguous mismatches automatically set `needsHumanReview: true`, `reviewReason: "ambiguous_multi_field_mismatch"`, and `safeToAutoWriteErp: false` without blindly overwriting ERP amounts.
- **Dual Side-by-Side Audit Trail**: Every response preserves immutable `rawExtracted` alongside `normalizedInvoice` and `discrepancies[]`.
- **Safe n8n Routing**: The n8n blueprint branches on `isValid === true || safeToAutoWriteErp === true` for ERP writes and routes everything else to a Human Review queue with both raw and normalized payloads.

---

## Included Templates

| File | Platform | What It Solves |
|---|---|---|
| [`n8n-invoice-ocr-deterministic-audit.json`](./n8n-invoice-ocr-deterministic-audit.json) | **n8n (v1.1)** | Audits LLM/OCR invoices with BigInt math + safe single-field reconciliation. Only `isValid \|\| safeToAutoWriteErp` writes to Google Sheets/ERP; ambiguous errors route to Human Review with `rawExtracted` + `normalizedInvoice` side-by-side. |
| [`n8n-rag-table-safe-chunking.json`](./n8n-rag-table-safe-chunking.json) | **n8n** | Splits Markdown and HTML documents for RAG without slicing tables mid-row, auto-repeating headers on oversized tables and injecting `H1 > H2 > H3` breadcrumbs. |
| [`make-invoice-audit-and-mcp-config.json`](./make-invoice-audit-and-mcp-config.json) | **Make.com + Claude / Cursor MCP** | Make.com HTTP + Router scenario blueprint plus drop-in JSON configs for Claude Desktop and Cursor MCP Server. |

---

## Quick Start

### 1. Import Into n8n
1. Open your n8n workspace and click **Workflows → Add Workflow → Import from File**.
2. Select `n8n-invoice-ocr-deterministic-audit.json` or `n8n-rag-table-safe-chunking.json`.
3. Set `APIFY_TOKEN` in your n8n environment variables (create a free Apify account with `$5/mo` free usage—no credit card required).
4. Run a test execution and inspect the deterministic JSON output.

### 2. Connect to Claude Desktop or Cursor via MCP
Copy the snippet below into `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "miaodui-pure-compute": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "snowy_divide_r1t/structured-invoice-line-validator,snowy_divide_r1t/rag-table-aware-chunker"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Security & Zero-Scraping Guarantee

- **Zero Web Scraping & Zero SSRF**: Neither Actor accepts external URLs or performs outbound HTTP requests.
- **Zero Secrets in This Repo**: All templates reference environment variables (`$env.APIFY_TOKEN`) or placeholders (`YOUR_APIFY_API_TOKEN`).
- **Predictable Pay-Per-Event Pricing**: Pure in-memory Node.js execution at 128–256MB RAM with zero proxy fees.

## Support

Questions, edge-case samples, or enterprise requests: **miaodui.tw@gmail.com**

## License

MIT — see [`LICENSE`](./LICENSE).
