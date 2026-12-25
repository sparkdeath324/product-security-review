# product-security-review

**A security review skill for Claude Code that asks what your product must refuse before it asks what could go wrong.**

> While building an AI assistant that answers staff questions from a company database, we found it would say how many tables the database had, and it returned the SQL behind every figure.
>
> It had already passed two of our own security reviews. Nothing was broken into. We were hunting for harm, and the product was doing something it was never meant to do.
>
> We caught it during the build, before release, so no user ever saw it. Our reviews had missed it.

This skill is the method that would have caught it in review, written down, together with everything else that review round let through. Every line in it is there because leaving it out let something past a reviewer.

## Two questions, in this order

1. **What is the product for, and so what must it refuse to do at all?**
2. **What could it be made to do that causes harm?**

Most reviews, by people or by models, ask only the second. Scanners look for known bad patterns. Neither notices a product that works exactly as coded and still does something its owner never wanted.

So the skill makes the reviewer write a purpose sheet and a refusal list *before* reading much code. Once you know how a product works, what it does starts to look like what it should do, and behaviour outside its purpose stops standing out.

## What it catches

| It looks for | What that looked like |
|---|---|
| A refusal that lives only in the prompt | A rule in the model's instructions, and no code behind it |
| Hidden on screen, still sent | SQL in every response body and in stored history, behind a collapsed panel |
| The same fact by another road | The assistant stopped naming tables; the sign-in answer went on listing them |
| Content the client sends back and the server trusts | A "refresh" button that posts the query text for the server to run |
| Two parsers reading one text | A read-only check and the database disagreeing about where a quote ends |
| Tries counted after the slow check | 37 of 40 simultaneous wrong passwords evaluated, against a limit of 5 |
| A change that never reaches live sessions | A blocked user, still signed in |
| Limits a hang-up defeats, logs that noise can bury | A permit never given back; the real event pushed off the administrator's page |
| Work done with high rights | An update script run as root, reading its package from a folder the service can write |
| Keys and certificates on the day they change | One certificate built into an app, and every installed copy locked out on renewal day |
| Secrets protected less than claimed | The model's key readable by every account on the server |
| A fix whose test passes with the bug still there | Six protections removed at once; the whole suite stayed green |

The examples come from the review this skill grew out of and from the trial described under [Honest limits](#honest-limits).

## How a review runs

| Step | What happens |
|---|---|
| 1 | **Purpose sheet.** Who uses it, what they should get, what it must refuse. The owner's own requirements ("only on the local network", "everything encrypted", "two-step sign-in for everyone"). Every link data travels over. |
| 2 | **Map the surface.** Entry points and where each one checks who is asking, the tools handed to an AI model, data stores, anything that runs with high rights, keys, the release pipeline. |
| 3 | **Themed passes**, chosen from the map. Each has its own checklist, read in full before the pass. |
| 4 | **Run things.** Start a local copy and capture real response bodies, send wrong passwords at the same moment, hang up mid-request, change a role under an open session, push write attempts through the whole chat loop. |
| 5 | **Test the tests.** For each security fix: would its test still pass with the bug present? Take the fix out in a scratch copy and see. |
| 6 | **Second reader.** A sub-agent with a fresh context gets the files and the method, never the first reader's conclusions. |
| 7 | **Report**, in a fixed shape. |

Three rules run through all of it:

- **Evidence, or it is a guess.** Every claim, "sound" as much as "broken", is labelled *ran*, *traced* or *pattern*.
- **No code is changed** unless you ask. Experiments happen in a scratch copy, against a local instance with throwaway data.
- **What was not run on the real platform is said separately**, with the exact checks for you to run there.

## The report you get

```
1. What it is for
2. Owner's requirements        met / partly / not met / could not check, by what, with evidence
3. What it must refuse         enforced in code, or prompt only, and what happened when tried
4. Links, keys and secrets     what travels, how it is encrypted, where each private half lives,
                               what stops working on renewal day
5. Findings                    severity, confidence, evidence, scenario, smallest fix, test
6. Needs checking              below the bar, serious if real, and what would settle it
7. Checked and found sound
8. Not run on the real platform, and the checks to run there
```

It leads with what the owner asked for, because that is what the owner reads first.

A finding looks like this one, from the trial on a small sample app:

```
### 3. The app sends the query text back, and the server runs it  (server.py:98)
- Severity: HIGH. Confidence: 10/10. Evidence: ran.
- Code: server.py:101   columns, rows = assistant.run_sql(body.get("sql", ""))
        app.js:59       api("/api/rerun", { sql: lastSql })
- Scenario: any signed-in member of staff posts {"sql": "SELECT name, role, pw_hash FROM users"}
  to /api/rerun and gets every account's password hash. No AI is involved.
- Smallest fix: store the query on the server when the assistant writes it, give the app a
  reference, and accept only that reference on /api/rerun.
- Test: none. Missing: given a signed-in user, when they post SQL of their own to /api/rerun,
  then it is refused.
```

## Install

**As a plugin** (Claude Code), inside a session:

```text
/plugin marketplace add sparkdeath324/product-security-review
/plugin install product-security-review@sparkdeath324
```

**As a plain skill**, for all your projects:

```bash
git clone https://github.com/sparkdeath324/product-security-review.git
cp -R product-security-review/skills/product-security-review ~/.claude/skills/
```

For one project only, copy the same folder into that project's `.claude/skills/` instead. If the skill does not show up in a running session, type `/reload-skills`.

## Use

Ask in your own words. The skill is picked up from its description:

```text
Review the security of this project.
Is this safe to release?
Check this fix before it goes out.
Just review the sign-in.
```

Or call it by name: `/product-security-review` as a plain skill, `/product-security-review:product-security-review` as a plugin.

It works at three sizes: the **whole product**, **one change** (a diff, a branch, a fix), or **one area**.

Tell it what the owner requires if that is not written down anywhere in the project. A requirement it does not know about is one it cannot check.

Expect a long run. It starts your app locally, writes throwaway scripts in a scratch folder, and hands part of the work to sub-agents. Claude Code will ask permission for those commands in the usual way.

## Honest limits

- **Tried once.** One trial: a small assistant app for a bookshop's staff, written for the purpose, with 18 mistakes planted in it and a test suite that passed anyway. A fresh agent that was given only the skill and the app found all 18, and two real problems nobody had planted. The edits made after that trial were not tried again, and no run was made without the skill for comparison, so the trial shows that the method is followed, not how much it adds. The sample app is not published here.
- **A first pass.** It does not replace a professional penetration test for a product that holds sensitive data.
- **Shaped by where it came from.** The lessons are from one real product, reviewed while we were building it: an AI assistant over a SQL database, a desktop app, and a service with its own updater. It is strongest on products that look like that.
- **Local only.** It runs things against a local copy with scratch data, never against production. If your environment refuses a step, it lists that step as not run and does not work around it.
- **It reads, it does not fix.** The output is a report.

## What is inside

```
skills/product-security-review/
  SKILL.md                              the skeleton: order of work, what to run, the report shape
  references/
    purpose-and-refusals.md             purpose sheet, refusal list, owner's requirements, links
    data-in-and-out.md                  what reaches the client, what the client sends back, third parties
    sign-in-and-sessions.md             counting tries, races, changes reaching live sessions, second factor
    text-checks-and-ai-tools.md         which tool carries out a talked-into request; two parsers; name lists
    limits-and-logging.md               limits before sign-in and per person, hang-ups, what the log loses
    updaters-and-keys.md                high-rights work, private keys, secrets at rest, putting an update back
    evidence-and-reporting.md           testing the tests, the second reader, severity, what to leave out
    baseline-checks.md                  secrets in history, dependencies, pipeline, the classic code flaws
```

`SKILL.md` stays short. The reference files are loaded only for the passes a product needs.

## Add a lesson

The reference files are lists of specific things that got through a review. If something got past yours, that is the best contribution there is. A good one says three things:

1. what got through, in one neutral sentence with no names;
2. what to look at to catch it;
3. what to record as evidence.

## Credits

Builds on the `cso` skill from [gstack](https://github.com/garrytan/gstack) by Garry Tan: the phases, the confidence scores, the rules for what to leave out and the rule that the reviewer changes no code. See [NOTICE.md](NOTICE.md).

## Licence

[MIT](LICENSE)
