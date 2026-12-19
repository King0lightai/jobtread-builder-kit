# Bills from email

> **Status: recipe.** Uses JobTread's standard workflow steps; build it on a test job first and check each step's options in your editor.

**The idea.** Give Vendors one address for bills. Every email that lands
there becomes a note on the right job with the bill attached, and the office
gets a ping to enter it.

**Trigger:** Email. JobTread gives the workflow its own inbound address once
it's active. The trigger hands you the subject, body, sender and attachments.

**Steps**

1. **AI Agent** (JobTread's own AI step): "From this email's subject and body,
   find the job number or job address, and output the job." Give it the sender
   and subject.
2. **Filter:** a job was found. (Add a sibling branch with the opposite
   filter that notifies the office: "Bill from {{trigger.from.name}}
   couldn't be matched to a job.")
3. **Create Comment** on that job, internal only: "Bill from
   {{trigger.from.name}}: {{trigger.subject}}", with the attachment links.
4. **Create Notification** to whoever enters bills.

**Avoid**

- JobTread also offers a company email address where its built-in AI enters
  bills and receipts (check your company settings). Try that first; this recipe is for when you want
  your own routing or a person in the loop.
- Ask Vendors to put the job number in the subject line. It's the one thing
  that makes matching reliable.

**With JT Power Tools:** the Bills Inbox does this end to end: a bills
address, Vendor allow-list, and a queue where bills wait for approval.
