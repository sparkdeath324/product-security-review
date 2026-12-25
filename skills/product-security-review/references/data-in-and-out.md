# What reaches the client, what comes back, what leaves

Three passes: internal details going out to the client; things the client sends back that the server acts on; data going to third parties.

## 1. Follow every internal detail to the client

Internal details are things the user has no use for and an attacker does:

- the text of queries; table and column names;
- raw database errors (driver messages carry object names, constraint names and the engine version);
- stack traces and file paths;
- internal ids, especially ones that count upwards;
- other users' names and addresses;
- the model's raw tool calls and tool results, and its instructions;
- configuration values, host names.

For each kind, start where it is made (the query builder, each `catch`/`except`/error conversion, each tool result) and follow it forward to three places:

1. **Every response body.** Read the code that builds the response: each field, each streamed event, each error body, each header. Then run it and capture the raw response (`curl`, the network tab) and read every field. Do not go by what the screen shows. A panel collapsed by default, or a field the app ignores, was still sent.
2. **What is stored.** Chat history, audit entries, caches, exports, and what the app keeps on the user's computer. Read the history and export endpoints separately from the live answer; they often return more.
3. **What the model is shown**, since it may repeat it. See `text-checks-and-ai-tools.md`.

**Items saved before a fix.** When a fix stops a detail being sent, stored items from before the fix still hold it. Check which of these the fix does: stops storing it; cleans the old items; strips it when reading. If none, the old items still leak. Stored instructions count as well: a conversation that keeps its first prompt keeps the old rules. Search and export read old items by their own code, so try each of them on an item saved before the fix.

**Errors.** List every place an error becomes a response. Raw error text to the client (`str(e)`, `err.message`, `{:?}`, `e.toString()`) is a finding. The sound shape is a fixed message and a reference number to the client, with the full error in the server's log under that number.

**Record**, per kind of detail: where it is made; where it stops (file and line), or the response field or stored column it turns up in, with the captured response.

## 2. What the client sends back must be something the server issued

List every request field where the client returns something it was given earlier, or sends something the server will run or trust:

- a query, filter or expression to "re-run", "refresh" or "export";
- the earlier conversation, when the client holds it and the server feeds it back to the model (can the client add a message in the system, assistant or tool role?);
- a tool name with arguments;
- a file path or template name;
- a price, total, role, or user id;
- a token that is not signed, or signed but not checked.

The rule: the server acts on a **reference** to an item it stored (an id, looked up on the server, and belonging to this user), never on **content** that came back from the client. Content that must make the round trip needs a signature made with a key only the server has, checked over every field.

Test it: send back something changed (different query text, another user's id, an extra system message) and see what the server does.

**Record** the handler's file and line, the request you sent, and the result.

## 3. Data that leaves to a third party

List every outbound call: AI provider, error reporting, analytics, update checks, licence checks, mail and text messages, and fonts, scripts or images that the app window loads from elsewhere.

For each:

- **What exactly is sent.** Read the code that builds the payload. If you can run locally, point the call at a stand-in address you control and capture one. Look for: whole rows where a total would do, personal details, the schema, the model's instructions, user names, file paths, secrets.
- **What control decides it.** A setting? Who can change it, and what is the default? Is there a filter on columns or rows before sending? Is the provider's retention or training option set? Is there a record of what was sent?
- **Whether it matches** the owner's requirement and what users were told.
- **The link itself**: goes in the links table (`purpose-and-refusals.md`), with who checks whom.

**Record**: destination, payload fields, the control, file and line, and a captured payload if you ran it.
