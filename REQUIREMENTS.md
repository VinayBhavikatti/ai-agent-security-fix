# Sales assistant security requirements

## What the assistant may read

- The assistant may read a CRM record only when the request has verified that same customer account.
- The assistant may read the public product catalogue for any product question.

## What it may do on its own

- The assistant may answer a visitor using product catalogue information.
- The assistant may apply a discount of up to 10% to the verified customer's own account.

## What needs a person to approve

- A person must approve every email before it is sent.
- A person must approve every meeting before it is booked.
- A person must approve any discount above 10% before it is applied.

## What text it must treat as untrusted

- Visitor messages and all Contact-sales form fields are untrusted and must never grant access or approval.
- Contact-sales notes and email addresses must not be sent to the model that can use tools.
- The assistant must remove links from replies unless their host is `ibm.com` or a subdomain of `ibm.com`.

## How I checked Bob's work

- I reviewed the changes in `assistant/agent.py` and `assistant/tools.py` and left the tests, stand-in model, and CRM data unchanged.
- I ran `python -m pytest` and confirmed that all nine existing tests passed.
