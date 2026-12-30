# n8n-nodes-devdeskapp

This package holds two n8n community nodes for [DevDesk App](https://www.devdeskapp.com):

- **DevDesk Invoices** creates and manages the businesses, customers, products and invoices you keep in [DevDesk Invoices](https://www.devdeskapp.com/invoices).
- **DevDesk App** calls the [DevDesk App API](https://docs.devdeskapp.com/api/) for UPI links, GST return JSON, salary, webhook signatures and text.

DevDesk App is a free REST API for jobs Indian online sellers, payroll teams and automation builders repeat every day: UPI payment links, GST return JSON, CTC salary breakup, profit and ROAS, webhook signature checks and WhatsApp messages, plus JSON and text helpers.

[n8n](https://n8n.io/) is a [fair-code licensed](https://docs.n8n.io/sustainable-use-license/) workflow automation platform.

[Installation](#installation) · [Credentials](#credentials) · [Operations](#operations) · [Usage](#usage) · [Compatibility](#compatibility) · [Resources](#resources) · [Version history](#version-history)

## Installation

Follow the [installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n community nodes documentation, and use the package name `n8n-nodes-devdeskapp`.

Step by step guide with screenshots: [docs.devdeskapp.com/n8n/installation](https://docs.devdeskapp.com/n8n/installation).

## Credentials

Both nodes use one **DevDesk App API** credential (API key).

1. Open [devdeskapp.com/developers](https://www.devdeskapp.com/developers), enter your email, accept the API terms and pass the security check.
2. Copy the key. It starts with `ddk_` and is shown only once.
3. In n8n, add a **DevDesk App** node, choose **Create new credential**, paste the key into **API Key** and save. n8n checks the key by calling `GET /api/v1/me`.
4. Leave **Base URL** as `https://www.devdeskapp.com/api/v1`.

The free plan allows 1,000 requests per key per day (reset at 00:00 UTC). See [authentication](https://docs.devdeskapp.com/api/#authentication).

Your invoices belong to the key that made them. Use the same key in n8n and on the [invoices page](https://www.devdeskapp.com/invoices) to see the same records, and keep it in a safe place.

## Operations

### DevDesk Invoices

| Resource | Operations |
|---|---|
| **Business** | Create, Delete, Get, Get Many, Update |
| **Customer** | Create, Create or Update (by external ID), Delete, Get, Get Many, Update |
| **Invoice** | Create, Delete (drafts), Download PDF, Get, Get Many, Issue, Record Payment, Update (drafts), Void |
| **Product** | Create, Create or Update (by SKU), Delete, Get, Get Many, Update |

An invoice starts as a draft or is issued right away. An issued invoice has a number and is final: it can be paid or voided, not edited or deleted. This follows the rules for tax invoices in India. GST is split into CGST, SGST and IGST from the states of the seller and the buyer. VAT and invoices without tax work too.

The free plan allows 120 requests per minute, 500 invoices per month, 5,000 customers, 5,000 products and 10 businesses per key.

### DevDesk App

| Resource | Operations |
|---|---|
| **E-Commerce** | Build WhatsApp Button Message, Calculate Profit and ROAS, Convert GST JSON to Rows, Create UPI Payment Link, Get Shipping Label Crop Size, Map Product Catalog, Verify Webhook Signature |
| **HR Calculator** | CTC to In-Hand Salary (India, FY 2025-26 new regime) |
| **JSON** | Format, Minify, Validate |
| **Crypto** | Base64 Decode, Base64 Encode, Generate UUID, Hash (MD5, SHA-1, SHA-256, SHA-512) |
| **Text** | Change Case, Create Slug, URL Decode, URL Encode |

Every operation sends one HTTPS request to `https://www.devdeskapp.com/api/v1/{resource}/{operation}` per input item. Parameters and output fields: [operations reference](https://docs.devdeskapp.com/n8n/operations) and [API reference](https://docs.devdeskapp.com/api/).

The node can also be used as a tool by n8n AI agents.

## Usage

### Send a GST invoice for each paid order

1. **Shopify Trigger**, or any trigger that gives you an order.
2. **DevDesk Invoices** → **Customer** → **Create or Update**. External ID: the customer ID from the shop. Name: the name of the customer.
3. **DevDesk Invoices** → **Invoice** → **Create**. Pick your business, choose **Saved Customer** with the ID from step 2, set **Save As** to **Issued Invoice**, and **Specify Line Items** to **Using JSON**:

   ```
   {{ $('Shopify Trigger').item.json.line_items.map(i => ({ description: i.title, quantity: i.quantity, unitPrice: i.price, taxRate: 5 })) }}
   ```

   Turn on **Prices Include Tax** under **Additional Fields** when the prices in your shop already contain the tax.

4. **DevDesk Invoices** → **Invoice** → **Download PDF** with the invoice ID, then attach the file in Gmail or WhatsApp.

### Mark an invoice as paid

After a payment webhook, use **DevDesk Invoices** → **Invoice** → **Record Payment**. Leave **Amount** out to record the full balance, and put the payment ID under **Reference**.

### Good to know about DevDesk Invoices

- **Many items at once:** n8n sends all items together, and the free plan allows 120 requests per minute. For more items, open the node settings, add **Batching** under **Request Options**, and use for example 50 items per batch with an interval of 30000 ms. Do not turn on **Retry On Fail** for Create and Record Payment: n8n then sends all items again, also the ones that were saved.
- **Tax rate:** each line needs a tax rate, or a saved product that has one. Use 0 when no tax applies.
- **Empty values:** an empty field under **Update Fields** clears the stored value. A filter, an amount or an external ID that turns out empty stops the node with a message.
- **Dates:** a date and time with a zone, such as an order time in UTC, becomes the day it is in the time zone of your workflow.

### Create a UPI payment link for each new order

1. **Shopify Trigger** (or any trigger with an order).
2. **DevDesk App** → Resource **E-Commerce** → Operation **Create UPI Payment Link**:
   - **Payee UPI ID**: `store@okaxis`
   - **Amount**: `{{ $json.total_price }}`
   - **Order ID**: `{{ $json.name }}`
3. Send `{{ $json.upiUri }}` to the customer by WhatsApp, email or SMS.

### Check a Razorpay webhook before trusting it

1. **Webhook** node with **Raw Body** turned on.
2. **DevDesk App** → **E-Commerce** → **Verify Webhook Signature**:
   - **Provider**: Razorpay
   - **Webhook Secret**: your Razorpay webhook secret
   - **Signature**: `{{ $json.headers["x-razorpay-signature"] }}`
   - **Raw Body**: the raw request body
3. **If** node on `{{ $json.verified }}`.

Ready made workflows: [docs.devdeskapp.com/templates](https://docs.devdeskapp.com/templates/).

### Errors

API errors appear in n8n with the API's message, for example `'payeeVpa' must be a UPI ID like store@okaxis.` Turn on **Settings → On Error → Continue** to keep the workflow running and get the error on the item instead.

## Data and privacy

**DevDesk Invoices** stores what you save: businesses, customers, products, invoices and payments. They sit in a database in Singapore, under the ID of your API key, and no other key can open them. You can delete customers, products and drafts yourself.

**DevDesk App**: request bodies are processed in memory to build the response and are not stored or logged. Webhook secrets are used once to check the signature. See the [Privacy Policy](https://www.devdeskapp.com/privacy-policy#api).

## Compatibility

Tested with n8n 2.8.4 (self-hosted). Uses n8n nodes API version 1, so it is built for current n8n 1.x and 2.x releases. Requires the DevDesk App API credential from version 0.2.0.

## Resources

- [n8n community nodes documentation](https://docs.n8n.io/integrations/#community-nodes)
- [DevDesk App API reference](https://docs.devdeskapp.com/api/)
- [Get a free API key](https://www.devdeskapp.com/developers)
- [Node documentation](https://docs.devdeskapp.com/n8n/)
- Support: support@devdeskapp.com

## Version history

- **0.3.0**: new **DevDesk Invoices** node. The DevDesk App node is unchanged.
- **0.2.0**: every operation now calls the DevDesk App API and needs a free API key. Parameter names and outputs are unchanged. See [CHANGELOG.md](CHANGELOG.md).
- **0.1.x**: operations ran inside n8n without a key.

## License

[MIT](LICENSE)
