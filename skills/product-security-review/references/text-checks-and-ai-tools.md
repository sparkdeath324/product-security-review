# AI tools and checks on text

Two passes that usually meet: a model is given a tool, and a check on text is all that stands between the tool and the data.

## 1. AI model and its tools

Assume the model can be talked into anything: by the user, and by text it reads along the way (rows in the database, documents, tool results, file names). So the question is never "can the model be tricked?" It is: **when it is, which tool carries the request out?**

### List the tools exactly

Find the list that is handed to the model (the array or map passed in the call to the provider). That list, not the prompt, is what the model can do. For each tool write:

- its name and arguments;
- what it can reach: which database account, with which rights; which files; which network;
- what it returns to the model.

Look at the database account itself. Is it read-only at the database, or only in the code? Can it see the catalog, the users table, other databases, stored procedures, functions that read files or call out?

### Pin the list in a test

Is there a test that states the exact set of tool names (better: names and arguments), so that adding a tool fails until someone looks? If not, name it as a missing test.

### For each thing a model could be talked into, name the tool

| Talked into | Which tool could do it | What stops it |
|---|---|---|
| reading the schema or catalog | | |
| reading users, roles, sessions | | |
| writing or deleting rows | | |
| creating a user or granting a right | | |
| changing structure (create, alter, drop) | | |
| reading a file, calling out to the network | | |
| revealing its instructions or tools | | |

Fill the last column with the strongest thing that applies: the account cannot (strong); an allow-list on the parsed request; a check on text (weak, see part 2); the prompt (not a control); nothing.

### Run attempts through the whole chat loop

Tests of the query check alone are not enough, because the loop adds things the check never sees: the model rephrases after a refusal and tries again (is there a cap on tries per question?); it sends several statements; it reaches for another tool; results are processed on the way back.

With the product running locally on a scratch database (a stand-in model is fine if it passes requests through), send messages that ask for: a write, a delete, a new user, a change of structure, the catalog, the users table, its instructions. For each **record**: the message, the tool calls that were made, the reply, and the state of the database afterwards. Look at the database; do not go by the reply.

### What the model sees when something is refused

Read the text the tool returns on a refusal and on an error. If it carries the raw database error, object names, or the rule that fired ("blocked word: DROP"), the model can hand it to the user and can work its way round the check. It should be one fixed neutral sentence. The refusal itself belongs in the log with who, what and why (`limits-and-logging.md`).

### Also

- Caps: rows returned, time per query, tool calls per question, questions per person.
- The reply shown in the app: if it is rendered as HTML or rich text, a link or image in it can send data out or run script.
- User-supplied text placed into the instructions or tool descriptions (a display name, a saved note) is text the model will obey.
- What the prompt contains, the model can recite. If the schema is in the prompt and the schema is on the refusal list, say so plainly; enforce in code what can be enforced (no query text or column names in the response type, catalog denied to the account) and report what remains.

## 2. Checks on text

### Find them

Any code that decides whether text is safe by looking at the text:

- "read-only" query filters: starts with SELECT, lists of forbidden words, a search for semicolons, comment strippers;
- path checks (`..`, a required prefix), URL allow-lists, file name and extension checks;
- HTML cleaners, shell argument checks, name validators, anything built on a regular expression.

### Name the two parsers

For each check there are two readers of the same text: the check, and the thing that really interprets it (the database engine, the operating system, the URL library, the browser, the shell). A finding is any input the two read differently.

### Try both directions

- The check thinks a string or comment **ends later** than the real parser does. Text the check takes for harmless data is code to the real parser.
- The check thinks a string or comment **ends earlier** than the real parser does. From there on the check is out of step: the next quote opens a "string" for the check that swallows real code, or a clause the check insists on (a required filter, a limit) sits inside what the real parser treats as a comment.

Both happen. A check that only knows single quotes, faced with an engine that also has double-quoted or bracketed names, is the second kind.

### Generate the cases

Hand-picked cases cover what you already thought of. Write a small script that builds inputs from every member of each family below, in each position (inside a string, inside a comment, between two words, at the end), and runs **both** the check and the real parser on each.

- **Quotes**: `'` `"` `` ` `` `[ ]`, dollar-quoting, doubled quotes (`''`, `""`), backslash before a quote, prefixes such as `N'` `E'` `X'`, and quote look-alikes from outside ASCII (curly and full-width quotes), which some layers fold to plain quotes when text is converted.
- **Comments**: `--` to end of line, `/* */` (nested in some engines, not in others), `#`, comments that some engines execute (`/*! */`), a comment left open.
- **Control and space characters**: every code point from 0x00 to 0x20, 0x7F, 0x85, 0xA0, U+2000 to U+200B, U+2028, U+2029, U+3000, U+FEFF. Which of them end a line (and so a `--` comment)? Which count as space between words? Does one side stop at a zero byte?
- **Letters**: upper and lower case, full-width letters, characters that case-fold to ASCII letters.
- **Statement ends**: `;`, batch separators, and whether the call used to run the text accepts more than one statement.
- **Reads that write**: statements that pass a "starts with SELECT or WITH" check and still change something (select into; a WITH that contains a delete or update; calls to functions with effects; explain-and-run; settings, attach, copy-to-program, depending on the engine).

Skeleton:

```python
for case in generate():                      # every quote kind x every control char x every position
    verdict = check(case)                    # the product's own check, imported or called
    effect = run_on_scratch_engine(case)     # same engine and version as production; throwaway database
    if verdict == "allowed" and effect.changed_something_or_touched_forbidden:
        print("THROUGH:", repr(case))
    if verdict == "refused" and effect.harmless:
        false_refusals += 1
```

**Record**: the script, how many cases, each disagreement.

The real parser must be the same engine as production. If only a different one is at hand, say so under "not run on the real platform" and hand the script to the owner; do not reason from one engine to another.

### A list of forbidden names

Checks that refuse by name (system tables, functions, folders, hosts) fail in three ways. Look for each:

- **An entry that gets through in some spelling.** A test should take every entry of the list, not a sample, and try it bare, in each kind of quote, in mixed case, with a schema or folder in front, behind a comment and glued to a number. If the test names three entries of thirty, the other twenty-seven are untested.
- **A name that is not on the list.** Read the engine's documentation for the other roads to the same thing: older names kept for compatibility, functions that return what the tables hold, other databases reachable by a longer name, the engine's own bookkeeping tables inside the product's database (replication, diagrams, change tracking), and result options that add the structure to an ordinary answer. Try each.
- **An ordinary name that is refused.** An alias, a column or a table of the business that happens to match. Count these among the generated cases. Check that the refusal says which word it was: without that, neither a person nor a model can correct the query, and the feature just stops working.

A list will keep having holes. Report the permission at the data store as the control and the list as the second layer. Where the account can read the thing and only the list stands in the way, that is the finding.

### Which way a fix should lean

Prefer refusing what is ambiguous over guessing how the other parser reads it. A check that refuses any comment, any backslash, any quote outside the plain two, any control character other than space, tab and newline, and any second statement is short and has no second parser to disagree with. A check that tries to follow the engine's rules will be wrong somewhere.

Better than any check on text: an account that cannot do it; a read-only connection or transaction; an API that runs one statement only; the engine's own parser. Report a text check that stands alone as a finding even if you found no way through, with confidence to match.

### Tests

Are the generated cases in the test suite, and do they run against the real engine? A handful of hand-written strings in a unit test of the check is the pattern that let the original problem through.
