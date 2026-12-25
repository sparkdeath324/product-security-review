# Limits and logging

General worry that a server "could be overwhelmed" is not a finding. The specific things below are.

## 1. Limits

### Per person

For each costly action (a question to the model, an export, a report, a slow hash), is there a limit per signed-in person? A single global cap lets one person use it all. A limit per address alone is not a limit per person.

### Before sign-in

List everything reachable with no session: sign-in, set-up, reset, version and health pages, static files, the upgrade to a long-lived connection. For each, what does one request cost the server (a slow hash is the usual one), and what limits it, per source and overall?

### Size of input

- The whole request body: is there a cap? If you believe the framework sets one by default, check that in its documentation for the version in use.
- Each field: names, questions, file names, anything that is stored or logged.
- Depth and number of items in structured input; uploads; headers.
- The conversation sent to the model: does it grow without end?

### Size of each log entry

Find every value from a request that is written to a log or an audit table: the name on a failed sign-in, the question, the error text, the browser's name. Each needs a cap on length, and line breaks and control characters made harmless (otherwise one request writes what looks like several entries). An unlimited name on a failed sign-in means someone who is not signed in can fill the disk and bury real entries.

### When the client hangs up

Three moments: while waiting in a queue or for a permit; while slow work is running; part-way through a streamed answer.

For every counter, permit, "in progress" entry and lock, check that it is given back on **every** way out: success, error, crash, time-out, and the request being cancelled because the client went away. Suspect any release that is written as ordinary code after a wait, and not in a `finally`, `defer`, guard object or drop handler.

Then the opposite fault: **a cap that hanging up defeats.** The permit is given back when the client disconnects, but the query or the model call carries on in the background. Hang up and reconnect in a loop and the server ends up running many times the cap.

Test both, locally:

1. Start a slow request and cut the client (`curl --max-time 1`, or close the socket). Repeat more times than the cap.
2. Send a normal request. If it waits for ever or is refused, permits leaked.
3. Count the work still running on the server (queries in progress, model calls). More than the cap means the cap is defeated.

**Record** the cap, how many you cut, and both results.

### Time-outs and queues

A time-out on every outbound call and every query, and on reading a slow request body. Queues with a bound, and a refusal when full.

### Limits as a weapon

Can someone with no account lock out the administrator by guessing wrong on purpose? What is the way back in?

## 2. Logging

### Refused attempts belong in the log

Each of these should leave an entry saying **who** (account and source address), **what** (the action and a capped copy of the input) and **why** (which rule): a failed sign-in, a lockout, a role refused, a tool call or query refused by a check, a rate limit hit, a bad token, input over the size cap.

A refusal that leaves no trace lets someone try a thousand variations unseen. Missing logs are not a finding in general; a refusal that the administrator relies on seeing is.

### Can noise push real events out of view?

How does the administrator see events: the latest N on a page, a file that rotates by size, a table trimmed to a number of rows? If entries that cost nothing to cause (failed sign-ins under made-up names, from someone not signed in) share that space with real events, a burst of them hides the real ones. Look for: separate space per kind of event, repeated entries folded into one, a filter by importance.

### What is in the log, and who can read it

- Secrets written by accident: passwords typed into the name field, tokens in addresses, whole questions and answers with personal details, query text with data.
- Who can read, change or delete the log. Can the service that writes it also rewrite it?
- Sensitive actions that succeed are logged too: sign-in, role change, reset, export, settings changed, update installed.

**Record**, for each item: the file and line of the limit or the log call, or "none found" with what you searched for; and what you ran.
