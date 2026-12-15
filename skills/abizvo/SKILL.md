---
name: abizvo
description: Work with the user's Abizvo business — customers, leads, quotes, contracts, jobs, schedule, invoices, stock, website and reports. Use when the user asks about their own business records or wants a quote, contract, invoice, message or order drafted.
---

# Abizvo

Abizvo is the user's business system. Use the Abizvo connector's tools; never guess figures.

## Reading
- Start with get_business_snapshot when the question is broad ("how's business?").
- Look a customer up with get_customer before drafting anything for them.
- Show money as the tool returns it, in the currency the record carries.

## Drafting
- Every propose_ tool files a proposal. Nothing is sent or saved until someone approves it at https://abizvo.com/app/approvals. Say so: "drafted, waiting for your approval", never "done".
- Confirm the customer, the lines and the total with the user before calling a propose_ tool.
- Never invent a customer, price, review or testimonial.

## Contracts
- Read one with get_contract_details (by number, e.g. CT-0004): its lines and whether each is one-time or recurring, what still blocks sending it, and where each signer stands.
- propose_contract_from_quote drafts a contract from a quote; the quote is not changed or accepted. The business then says in Abizvo whether each line is one-time or recurring.
- propose_send_contract_for_signature asks the customer to sign. Call it only when get_contract_details shows nothing blocking; once approved it e-mails the customer, so confirm with the user first.

## Limits
- One business per connection: the one the user picked when signing in.
- If a tool is refused, report the refusal; the owner controls access under Automation & AI → Connected AI.
