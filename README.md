# Sears William: U.S. Healthcare Costs (MCP server)

**Free, read-only MCP access to published U.S. healthcare cost data: drug prices, Medicare costs, hospital profiles and prices, 2027 Marketplace networks, Medicare Advantage denial rates and more, each answer with its source and a link to the full page.**

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.searswilliam%2Fhealthcare--costs-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.searswilliam/healthcare-costs)
[![mcp.so](https://img.shields.io/badge/mcp.so-listed-blue)](https://mcp.so/servers/sears-william-u-s-healthcare-costs)
[![MCP Market](https://img.shields.io/badge/MCP%20Market-listed-blue)](https://mcpmarket.com/server/sears-william-us-healthcare-costs)
[![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/searswilliam-com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

| | |
|---|---|
| **Endpoint** | `https://searswilliam.com/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC 2.0 over POST) |
| **Authentication** | None. Public, no API key. |
| **Version** | 2.2.0 (20 tools and 6 prompts, all read-only) |
| **Registry name** | `com.searswilliam/healthcare-costs` |
| **Website** | [searswilliam.com](https://searswilliam.com/) |

This repository documents the remote server. The server itself runs at searswilliam.com; there is nothing to install or host.

## Quick connect

**Claude (Claude.ai and Claude Desktop custom connector).** Add a custom connector and paste the URL:

```
https://searswilliam.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "searswilliam-healthcare-costs": {
      "url": "https://searswilliam.com/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "searswilliam-healthcare-costs": {
      "type": "http",
      "url": "https://searswilliam.com/mcp"
    }
  }
}
```

**Any client that only supports local (stdio) servers**, using the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "searswilliam-healthcare-costs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://searswilliam.com/mcp"]
    }
  }
}
```

Or run the bridge directly: `npx mcp-remote https://searswilliam.com/mcp`

**Check it with curl:**

```bash
curl -X POST https://searswilliam.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

All 20 tools are read-only. Answers return figures exactly as published on searswilliam.com, with the source, data date and a link to the full page.

| Tool | What it returns |
|---|---|
| `lookup_medication_price` | What U.S. pharmacies pay for a medication (CMS NADAC survey), the Mark Cuban Cost Plus Drugs cash price where available, and the Medicare negotiated price for the 37 negotiated drugs. |
| `lookup_state_healthcare` | For any U.S. state or DC: the ACA marketplace, Medicaid agency and expansion status, CHIP program, balance-billing protection rating, insurance regulator complaint link and phone, and links to state price and plan pages. |
| `lookup_medicare_cost` | The 2026 Medicare approved amount and typical 20% patient share for 65 common procedures and tests (CMS fee schedules), with the CPT or MS-DRG code. |
| `find_healthcare_tool` | Given a healthcare cost or insurance question, the most relevant free tool or guide on searswilliam.com. |
| `lookup_hospital` | Any of 4,449 U.S. hospitals by name, city, state or CMS Certification Number: address, type and ownership, CMS star rating, beds, inpatient stays, typical ER visit time, free-care income limit and price-file status. |
| `lookup_hospital_bill_check` | A hospital's list price compared with what Medicare paid for common inpatient stays (CMS 2024 data), or hospitals ranked for a procedure nationally or in a state. |
| `lookup_hospital_price_file_status` | The monthly price-file check badge for a hospital (Works, Outdated, Not in CMS format, Broken, Not found, Couldn't check, Exempt), or counts by status for a state or the U.S. |
| `lookup_drug_price_changes` | The latest weekly generic drug price changes for pharmacies (CMS NADAC): biggest increases and drops, commonly used drugs, brand-name list price changes and check dates. |
| `lookup_medicare_negotiated_prices` | Medicare maximum fair prices for a 30-day supply of the negotiated drugs for 2026, 2027 and 2028 (CMS), by drug or by year. |
| `lookup_medicare_advantage_denial_rates` | For a state (optionally a county and insurer): 2027 Medicare Advantage contracts with the share of standard prior-authorization requests denied in 2025, CMS 2027 star rating, plan count and premium range. |
| `lookup_hospital_marketplace_plans` | Which 2027 HealthCare.gov Marketplace plans list a hospital in their network, in the 29 HealthCare.gov states, with optional plan, insurer and metal-level filters. |
| `lookup_ai_answer_check` | The monthly AI Answer Check of how well Grok and Gemini answer 25 common U.S. health-cost questions: scores, each question, the correct answer from official sources, and each engine's grade. |
| `search_site` | Full-text search across every searswilliam.com page. Returns ranked passages with their URLs: retrieved text, not a generated answer. |
| `lookup_marketplace_plans_by_zip` | 2027 HealthCare.gov Marketplace plans for a ZIP code, household ages and yearly income, with the monthly price after the estimated premium tax credit, the full premium, deductible and out-of-pocket maximum. |
| `lookup_hospital_overview` | One combined answer for a U.S. hospital: CMS star rating, free-care income limit, monthly price-file status, price-transparency fines, list price compared with what Medicare paid, and 2027 Marketplace plan networks. |
| `lookup_adverse_reactions` | FDA adverse-event report counts for a medication (openFDA): total reports, serious reports, reports listing death, and the most-reported reactions. |
| `check_surprise_bill` | Whether the federal No Surprises Act likely protects a bill, including emergency care, an out-of-network provider at an in-network facility, and ambulance bills, and what to do next. |
| `lookup_denial_appeal_help` | Appeal deadlines and steps by plan type, the deadline date counted from the denial notice, and what to do for common denial reasons. |
| `lookup_insurer_complaint_contact` | The office that handles a complaint about a health plan: the state insurance department and, by coverage type, the Department of Labor or Medicare. |
| `analyze_medical_bill` | Checks bill charges line by line against 2026 CMS Medicare rates, and flags high markups, possible duplicates and unbundling. |


## Prompts

Version 2.2.0 adds 6 ready-made prompts:

| Prompt | What it starts |
|---|---|
| `drug_cost` | Compare published prices for a medication, recent price changes and reported side effects. |
| `check_hospital_bill` | Check bill charges against Medicare rates, compare the hospital's list prices with Medicare, and check surprise-bill protection. |
| `compare_marketplace_plans` | 2027 ACA plans for a ZIP, ages and income, with prices after the tax credit and estimated yearly cost. |
| `check_hospital` | One hospital answer: stars, free-care limit, price file, bill markup and 2027 plan networks. |
| `appeal_denial` | Appeal deadline for the plan type, what to do for the denial reason, and who to complain to. |
| `surprise_bill` | Check No Surprises Act protection and the next steps. |

## Example questions

- "What do pharmacies pay for metformin, and what does it cost at Cost Plus Drugs?"
- "Which generic drugs went up most in price this week?"
- "What is the Medicare negotiated price for Eliquis in 2027?"
- "How much does Medicare approve for a knee MRI?"
- "Tell me about Houston Methodist Hospital: star rating, beds and ER time."
- "How does this hospital's list price for a hip replacement compare with what Medicare paid?"
- "Does this hospital's price file work?"
- "Which 2027 HealthCare.gov plans list this hospital in network?"
- "Which Medicare Advantage contracts in Texas had the lowest prior-authorization denial rates?"
- "Where do I file a health insurance complaint in Ohio?"
- "My claim was denied. Which tool can help me appeal?"
- "How do I appeal a denied claim?" (full-site search)

## Data sources

The server returns data published on searswilliam.com. Sources named by the tools and their answers:

| Source | Used by |
|---|---|
| [CMS NADAC weekly survey](https://data.medicaid.gov/dataset/fbb83258-11c7-47f5-8b18-5f8e79f7e704) (what pharmacies pay for drugs) | `lookup_medication_price`, `lookup_drug_price_changes` |
| [Mark Cuban Cost Plus Drugs](https://costplusdrugs.com/) cash prices | `lookup_medication_price` |
| CMS Medicare Part D spending | `lookup_medication_price` |
| CMS maximum fair price data file (Medicare negotiated prices) | `lookup_medicare_negotiated_prices`, `lookup_medication_price` |
| CMS Medicare fee schedules (Physician Fee Schedule and hospital payment data) | `lookup_medicare_cost` |
| [CMS Care Compare](https://www.medicare.gov/care-compare/), CMS cost reports and IRS filings, via the searswilliam.com hospital profiles | `lookup_hospital` |
| CMS Medicare Inpatient Hospitals by Provider and Service, 2024 | `lookup_hospital_bill_check` |
| Hospital machine-readable price files, via the searswilliam.com monthly price-file check | `lookup_hospital_price_file_status` |
| [CMS Marketplace API](https://developer.cms.gov/marketplace-api/) (HealthCare.gov plan and provider data for 2027) | `lookup_hospital_marketplace_plans` |
| CMS Medicare Advantage and Part D landscape file, and 2025 prior-authorization denial figures from insurers' CMS-0057-F reports | `lookup_medicare_advantage_denial_rates` |
| searswilliam.com AI Answer Check (original monthly research, graded against official sources) | `lookup_ai_answer_check` |
| searswilliam.com pages | `lookup_state_healthcare`, `find_healthcare_tool`, `search_site` |

See [Data Sources on searswilliam.com](https://searswilliam.com/data-sources.html) for the site's full source list.

## What it does not do

- It returns **published reference prices**: for example the CMS NADAC pharmacy acquisition cost (what pharmacies pay, not the retail price you pay), Mark Cuban Cost Plus Drugs cash prices, and Medicare negotiated or approved amounts. It does **not** estimate what you personally will pay with your insurance, and it does **not** compare prices at individual local pharmacies.
- Figures are averages or Medicare amounts, not quotes. What a person pays depends on their plan, location and pharmacy.
- It is read-only: none of the tools change anything or access personal records.
- It does not give medical, legal, financial or insurance advice.

## Disclaimer

Information from this server is for general information only and is not medical, legal, financial or insurance advice. Confirm figures with the linked official source and, for decisions about your health or coverage, with a healthcare professional or your plan. See the [searswilliam.com disclaimer](https://searswilliam.com/disclaimer.html).

## Links

- Website: [https://searswilliam.com/](https://searswilliam.com/)
- Agent guide: [llms.txt](https://searswilliam.com/llms.txt) and [llms-full.txt](https://searswilliam.com/llms-full.txt)
- Server card: [https://searswilliam.com/mcp/server-card](https://searswilliam.com/mcp/server-card)
- Official MCP Registry: [com.searswilliam/healthcare-costs](https://registry.modelcontextprotocol.io/v0/servers?search=com.searswilliam/healthcare-costs) (metadata in [`server.json`](server.json))
- Listings: [mcp.so](https://mcp.so/servers/sears-william-u-s-healthcare-costs) · [MCP Market](https://mcpmarket.com/server/sears-william-us-healthcare-costs) · [mcpservers.org](https://mcpservers.org/servers/searswilliam-com)

## Contact

Partnerships and questions: [partnerships@searswilliam.com](mailto:partnerships@searswilliam.com) · [Contact form](https://searswilliam.com/contact.html)

## License

The documentation and configuration files in this repository are released under the [MIT License](LICENSE). The data and content served from searswilliam.com and returned by the MCP server are not covered by this license; they have their own terms on [searswilliam.com](https://searswilliam.com/) (see the [disclaimer](https://searswilliam.com/disclaimer.html)). Some datasets published on the site, such as the hospital directory compilation and the AI Answer Check, are marked CC BY 4.0.
