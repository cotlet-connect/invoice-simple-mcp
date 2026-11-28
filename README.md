# Invoice Simple API integration and MCP server: connect Invoice Simple to ChatGPT, Claude and any AI agent

Invoice Simple API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Invoice Simple account: estimates, invoices, clients, payments, expenses and receipts, on the same screens your login opens. No developer and no Invoice Simple API key needed. Cotlet is independent and is not affiliated with Invoice Simple.

**Does Invoice Simple have an API or an MCP server?** Invoice Simple has no public API and no Zapier or Make app (checked 23 Nov 2026). Its pricing page, help center and its own page for AI assistants name no API and no QuickBooks integration. It takes card payments through Stripe and PayPal, and its only AI feature is an AI Receptionist phone add-on. Invoice Simple has no MCP server and no ChatGPT or Claude app.

## What contractors and freelancers ask their AI to do in Invoice Simple

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Estimate from a voice note | "Make an estimate for the Patel deck repair from this voice note: 12 hours, two boxes of screws, stain. Show me before you save." | When a job comes in |
| Estimate to invoice, with extras | "Turn the accepted Patel estimate into an invoice and add the two extra items I did on site." | When a job ends |
| Overdue invoices | "List overdue invoices, total them per client and draft a polite reminder for each. Send nothing yet." | Weekly |
| Who has not paid and this month's income | "Which clients have not paid, and what did I invoice and collect this month?" | Weekly |
| Quarter for your accountant | "Export this quarter's invoices, payments and expenses with receipt photos into one folder for my accountant." | Quarterly |
| Expenses by tax category | "Sort this year's expenses into tax categories and list the receipts that are missing." | Before tax time |
| Statement for one client | "Find every invoice for Harbor Cafe and make one statement with what is paid and what is open." | When a client asks |
| Income in a spreadsheet | "Put each paid invoice in my Google Sheet with client, amount and date." | Your own endpoint, called from Google Sheets |
| Monthly invoices for repeat clients | "Make this month's invoices for my five repeat clients from last month's, with the new dates." | Monthly |
| Moving to another app | "Export all my clients, invoices and expenses to CSV so I can import them into Xero." | Once |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Invoice Simple API, built with Cotlet

Invoice Simple gives you no API and no Zapier app. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, QuickBooks, Xero, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `unpaid-invoices` | invoice, client, amount and days overdue, oldest first |
| `income-for-period` | invoiced and collected totals for a period, by client |
| `expenses-for-period` | expenses with category, amount and receipt link |
| `client-statement` | every invoice for one client with paid and open amounts |
| `open-estimates` | estimates waiting on a client, with total and days since sent |
| `draft-invoice` | saves a draft invoice from the lines you send; nothing is sent (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/unpaid-invoices \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=invoice-simple

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Invoice Simple once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Invoice Simple tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

Or with Docker:

```bash
docker build -t invoice-simple-mcp .
docker run -i --rm -e COTLET_API_KEY invoice-simple-mcp
```

Tools: `invoice_simple_guide`, `invoice_simple_status`, `invoice_simple_open`, `invoice_simple_read`, `invoice_simple_click`, `invoice_simple_type`, `invoice_simple_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install.

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 invoice_simple_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 invoice_simple_agent.py status    # is Invoice Simple ready in your Cotlet.dev account
python3 invoice_simple_agent.py guide     # Invoice Simple screens and sign-in link
python3 invoice_simple_agent.py read      # open Invoice Simple, read the page, close the browser
python3 invoice_simple_agent.py tools     # list Cotlet.dev tools
python3 invoice_simple_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Invoice Simple

These are real jobs Invoice Simple users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Invoice Simple account.

### Estimates and invoices

#### Can ChatGPT or Claude create an estimate in my Invoice Simple account from a voice note about the job?

Yes. Invoice Simple's only in-app AI is an AI Receptionist for calls. With Cotlet, ChatGPT or Claude turns your dictated note into line items and saves a draft estimate in your signed-in account. Nothing is sent until you say yes.

Ask your agent: "Turn this note from my site visit into line items and save a draft estimate in Invoice Simple for the client. Do not send it."

#### Can AI turn an accepted estimate into an invoice in Invoice Simple and add the extra items I did on site?

Yes. Invoice Simple converts an estimate into an invoice on its own. With Cotlet, your agent converts the accepted estimate, adds the extra items you did on site and shows you the invoice. Nothing is sent until you say yes.

Ask your agent: "Convert the accepted Hill deck estimate into an invoice, add two extra hours of labour and the new fixings, and show me the invoice before sending."

#### Can AI set up a deposit and a monthly payment plan on an Invoice Simple invoice?

Partly. Invoice Simple's deposit requests are on the Premium plan, and recurring invoices with automatic Stripe payments are for U.S. customers only. With Cotlet, your agent fills in the deposit and the recurring invoice on those screens. Cotlet takes no payments, and nothing changes until you say yes.

Ask your agent: "On the Brown kitchen invoice, request a 30 percent deposit and set up a monthly recurring invoice for the rest. Show me the settings first."

#### How do I automate monthly invoices for my repeat clients in Invoice Simple?

Yes. Invoice Simple has Recurring Invoices under More, with automatic payments through Stripe for U.S. customers. With Cotlet, your agent sets up one recurring invoice for each repeat client on your list. Nothing is created until you say yes.

Ask your agent: "Set up a monthly recurring invoice in Invoice Simple for each client on this list with their usual amount. Show me the first one before the rest."

### Unpaid invoices and reminders

#### Can an AI agent chase my overdue Invoice Simple invoices and write the reminder in the right tone?

Yes. Invoice Simple sends a reminder by hand from each invoice. With Cotlet, ChatGPT or Claude lists your overdue invoices, oldest first, and drafts each reminder in the tone you pick, friendly or firm. Nothing is sent until you say yes.

Ask your agent: "List my overdue Invoice Simple invoices, oldest first, and draft a polite reminder for each. Make the ones over 60 days firmer."

As an API endpoint: Yes. Save the overdue list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI add a late fee line and the wording to an overdue Invoice Simple invoice?

Partly. Invoice Simple treats a late fee as a line item you add by hand. With Cotlet, your agent adds the fee line and the wording to each overdue invoice you pick. Nothing changes until you say yes.

Ask your agent: "Add a 5 percent late fee line with a short note to each overdue Invoice Simple invoice on this list. Show me the changes first."

#### Can AI tell me which clients have not paid and sum my income this month from Invoice Simple?

Yes. Invoice Simple's Reports show paid totals by month, client and item. With Cotlet, your agent reads the unpaid invoices and this month's paid ones, lists who owes what and adds up your income.

Ask your agent: "List the clients who have not paid in Invoice Simple with amounts, and sum the invoices paid this month."

As an API endpoint: Yes. Save the owed-and-paid summary as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### How do I turn on automatic payment reminders for every invoice in Invoice Simple?

Yes. Invoice Simple has automatic reminders under Settings > Manage Payments, for invoices with payment terms. With Cotlet, your agent opens that setting and switches it on, then lists open invoices that have no payment terms. Nothing changes until you say yes.

Ask your agent: "Turn on automatic payment reminders in Invoice Simple and list my open invoices that have no payment terms set."

### Accountant, QuickBooks and sheets

#### How do I connect Invoice Simple to QuickBooks Online so paid invoices and expenses land in my books without retyping?

Partly. Invoice Simple names no QuickBooks integration and offers its own Bookkeeping add-on instead. With Cotlet, your agent reads paid invoices and expenses in Invoice Simple and enters them in QuickBooks Online, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take this month's paid Invoice Simple invoices and expenses and enter them in QuickBooks Online. Show me the list before you enter anything."

As an API endpoint: Yes. Save the monthly read as an endpoint in Cotlet and call it from n8n, Make or Zapier on the 1st to feed QuickBooks.

#### How do I get my Invoice Simple income into a Google Sheet that updates itself?

Yes. Invoice Simple exports an invoice summary by hand from Settings. With Cotlet, your agent reads your paid invoices and adds the new ones as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add this week's paid Invoice Simple invoices to my Google Sheet, one row each with client, date and amount."

As an API endpoint: Yes. Save the paid-invoice read as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to update the sheet.

#### How do I send my accountant everything from Invoice Simple each quarter without emailing PDFs by hand?

Yes. Invoice Simple exports invoice and expense summaries from Settings, and Reports show totals by client and item. With Cotlet, your agent runs the quarter's exports and gathers the files and totals into one pack. Nothing is sent to your accountant until you say yes.

Ask your agent: "Export last quarter's invoice and expense summaries from Invoice Simple and put them with a totals-by-client table into one folder for my accountant."

As an API endpoint: Yes. Save the quarter pack as an endpoint in Cotlet and call it from n8n, Make or Zapier at each quarter end.

#### Can AI sort my receipts and expenses in Invoice Simple into tax categories before tax time?

Yes. Invoice Simple keeps expenses with scanned receipts, and its Bookkeeping add-on categorises bank transactions. With Cotlet, your agent reads the year's expenses, proposes a tax category for each and lists the ones with no receipt.

Ask your agent: "Read this year's Invoice Simple expenses, propose a tax category for each and list the ones with no receipt attached."

As an API endpoint: Yes. Save the categorised list as an endpoint in Cotlet and call it from n8n or Make each quarter.

### Exports and moving out

#### How do I export all my Invoice Simple invoices, clients and expenses to Excel or CSV before I cancel?

Partly. Invoice Simple exports invoice and expense summaries from Settings as PDF, XLSX or CSV, but its help centre shows no export for the client list. With Cotlet, your agent runs both exports and copies your clients from the Clients tab into a file you keep.

Ask your agent: "Export all my Invoice Simple invoices and expenses as CSV and copy every client with address, email and phone into a separate CSV."

#### How do I move my Invoice Simple data into Wave, Zoho or Xero so I can leave after the price rise?

Partly. Invoice Simple has no client export in its help centre. With Cotlet, your agent reads your clients, invoices and expenses and either builds CSV files for Wave, Zoho or Xero to import or adds each client in the new app. Nothing is added until you say yes.

Ask your agent: "Read all my Invoice Simple clients and add each one to Xero with name, address, email and phone. Show me the first five before you start."

#### How do I export my expenses with the receipt photos each quarter from Invoice Simple?

Yes. Invoice Simple's Export Expense Summary can include receipt images and is sent to your account email. With Cotlet, your agent runs it for the quarter, collects the file and photos from your inbox and saves them in one folder you keep.

Ask your agent: "Run the Invoice Simple expense export with receipt images for last quarter and save the file and photos into one folder."

As an API endpoint: Yes. Save the quarterly export as an endpoint in Cotlet and call it from n8n, Make or Zapier at each quarter end.

#### Can AI cancel my Invoice Simple subscription and ask for the refund, since support does not answer?

Partly. Invoice Simple cancels under Settings > Cancel Subscription, and its refund policy asks for a request by email to support. With Cotlet, your agent exports your records first and drafts the refund email. Cancelling and the refund stay in your own hands.

Ask your agent: "Export my Invoice Simple records and draft a short refund request email to support that quotes my plan and last charge."

### Clients and other tools

#### Does Invoice Simple work with Zapier or Make? I want something to happen when an invoice is paid.

Partly. Invoice Simple has no Zapier or Make app, and no webhooks were found, so nothing fires when an invoice is paid. With Cotlet, a check for newly paid invoices becomes an endpoint that n8n, Make or Zapier calls on a schedule to start your next step.

Ask your agent: "List the Invoice Simple invoices that were paid in the last hour with client, number and amount."

As an API endpoint: Yes. Save the paid-invoice check as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier, then add your next step.

#### Can I connect Invoice Simple to Google Calendar so a booked job turns into an estimate?

Partly. Invoice Simple's help centre shows no calendar link. With Cotlet, your agent reads booked jobs in Google Calendar and drafts an estimate for each in Invoice Simple, both signed in in your Cloud Browser. Nothing is created until you say yes.

Ask your agent: "Read next week's booked jobs in Google Calendar and draft an estimate in Invoice Simple for each. Do not send them."

As an API endpoint: Yes. Save the booked-jobs read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I send my Invoice Simple customers and paid invoices to my CRM or job app automatically?

Yes. Invoice Simple names no CRM or job app link. With Cotlet, your agent reads new clients and paid invoices in Invoice Simple and adds them to your CRM or job app, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add every new Invoice Simple client from this month to my CRM with name, phone, email and last invoice amount."

As an API endpoint: Yes. Save the new-client read as an endpoint in Cotlet and call it daily from n8n, Make or Zapier to push clients to your CRM.

#### How do I find every invoice for one client in Invoice Simple and send them a statement?

Yes. Invoice Simple creates a statement from the Clients tab, but its help centre shows no article on searching invoices. With Cotlet, your agent lists every invoice for the client, creates the statement and drafts the email. Nothing is sent until you say yes.

Ask your agent: "List every Invoice Simple invoice for Dana R., create her statement and draft the email to send with it."

#### How do I get a copy of every invoice I send in Invoice Simple emailed to me automatically?

Yes. Invoice Simple can email you a copy of each invoice and estimate you send, a setting in your account. With Cotlet, your agent finds that setting and switches it on. Nothing changes until you say yes.

Ask your agent: "Turn on the automatic email copy of invoices and estimates in my Invoice Simple account and tell me which address it uses."

## Questions from Invoice Simple users
**Does Invoice Simple have an API or a Zapier app?**

No. Invoice Simple has no public API and no Zapier or Make app (checked 23 Nov 2026). With Cotlet you build your own endpoints in your signed-in Invoice Simple account and call them from Google Sheets, Zapier, Make or n8n.

**How do I get Invoice Simple into QuickBooks or to my accountant?**

Invoice Simple names no QuickBooks integration. Your AI exports the quarter's invoices, payments and expenses with receipt photos into one folder, ready for your accountant or a QuickBooks or Xero import.

**Can ChatGPT or Claude make an Invoice Simple estimate from a voice note?**

Yes. Your AI turns the voice note or notes into estimate lines and saves a draft in your account. You check it before it goes to the client.

**Can an AI agent chase overdue Invoice Simple invoices?**

Yes. It lists overdue invoices per client and drafts a reminder for each. Nothing goes out until you say yes.

**Can AI sort my Invoice Simple expenses for taxes?**

Yes. It sorts the year's expenses into tax categories and lists the receipts that are missing.

**How do I export everything from Invoice Simple before I leave?**

Your AI exports your clients, invoices and expenses from the screens your login opens into CSV files that Xero, Wave or Zoho can import.

**Is there an Invoice Simple MCP server or ChatGPT app?**

No. Invoice Simple's AI Receptionist answers your phone. Cotlet is an unofficial MCP server for the ChatGPT and Claude apps and any MCP client.

## Find it on

- [Invoice Simple MCP server on Cotlet.dev](https://cotlet.dev/integrations/invoice-simple-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=invoice-simple&utm_content=find)
- [Invoice Simple API with Cotlet](https://cotlet.dev/integrations/api/invoice-simple?utm_source=github&utm_medium=readme&utm_campaign=invoice-simple&utm_content=find)
- [Does Invoice Simple have an API or MCP server?](https://cotlet.dev/api-mcp-status/invoice-simple?utm_source=github&utm_medium=readme&utm_campaign=invoice-simple&utm_content=find)

## More invoicing and trades apps on Cotlet

- [Joist MCP](https://github.com/cotlet-connect/joist-mcp)
- [Tradify MCP](https://github.com/cotlet-connect/tradify-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [MYOB MCP](https://github.com/cotlet-connect/myob-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
