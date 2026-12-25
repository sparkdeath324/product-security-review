# Evidence, tests, second reader, and the report

## 1. The test behind each security fix

For a change: each fix in it. For a whole product: each control you are about to call sound.

1. **Find its test.** If there is none, name the missing test in one sentence: given what, when what, then what.
2. **Ask whether the test would still pass with the bug present.** Read what it really exercises:
   - Does it go in through the real entry point (the request handler, the whole chat loop), or call a helper directly?
   - Does it assert that the harm did not happen (the row is unchanged, the field is absent from the response), or only that no error was raised?
   - Is it one request after another, when the bug needs several at the same moment?
   - Does it replace the very thing that enforces the rule with a stand-in?
3. **Take the fix out and watch the test fail**, where that is cheap. In a scratch copy of the project (not the working tree), undo the lines of the fix and run the test. A test that still passes proves nothing; report it. Record the command and the result.
4. **Tests that depend on the clock**: real sleeps, real time for lock-out windows, code lifetimes and expiry, anything near midnight or a month end, thresholds on how long something took. They pass or fail by timing and end up switched off. A clock that the test controls is the sound pattern.
5. **Break several things at once.** In a scratch copy, undo each protection the change claims, five or six in one go, and run the whole suite. Every one that leaves the suite green has no test. This takes minutes, and in the review this skill came from six breakages at once left every test passing.
6. **Tests that pin things**: the exact list of tools the model has; that every entry point either demands a full session or is on a short named list of public ones; the exact set of fields in each response the client receives.

## 2. A second reader, and running things

Reviewing your own work is not enough, and neither is reviewing a fix by following its author's reasoning: both check the cases that were already thought of.

- **Second reader with a fresh context.** Start a sub-agent that gets the files or the diff, the purpose sheet, and the reference files for the passes that apply (the method), and not your conclusions. Ask it what is wrong. Add what it found that you did not. A finding that both of you reached separately stands. For each finding that only you reached, give a verifier the file and line only, with the "leave out" rules below, and ask for its own judgement and score; drop or downgrade what it cannot confirm. If you cannot start a sub-agent, re-read from the entry points assuming the opposite of what you concluded, and write "self-checked only" in the report.
- **A fix for a finding gets reviewed too.** It is new code written quickly, often in the same files, and it brings its own gaps (a rule that reaches only new items, a list with holes, a migration that an earlier build defeats). Give it the same passes, read by someone who did not write it.
- **Say who ran what.** If the second reader ran something and you did not repeat it, the finding says "ran by second reader". Do not present its runs as your own.
- **Someone runs things.** These cannot be settled by reading: requests at the same moment; connections that hang up; the real response body; the real rights on installed files; the real certificate exchange; what the model actually does. Run them locally where you can (the list is in SKILL.md, step 4). The rest become checks for the owner.
- **Claims about a library.** Any finding or "sound" that rests on "this library does that by default" (a body size cap, cookie flags, whether a call runs more than one statement, whether a cancelled request stops its work, certificate checking, how values are compared): find the version in the lock file and read the documentation or source for it. Record where you read it. If you could not, write "from memory, not checked".

## 3. Real platform

Keep two lists as you go: what you ran and on what; and what was not run on the real platform. These commonly differ between your machine and the real one:

- file rights, links and service accounts on the real operating system;
- the real database engine: its parser, its permissions, the text of its errors;
- the real app window as against a browser: where it stores things, what it allows;
- certificate stores and firewalls;
- the installer running as the real high-rights account;
- the real model as against a stand-in.

For each item not run, write a check for the owner: numbered steps, what a sound result looks like, what means trouble. Short enough to do in minutes.

Do not write "verified" for something you only read, or ran on a different platform. Write "traced", or "ran on <what>".

## 4. Severity

- **CRITICAL**: someone not signed in, or any ordinary user, gets other people's data, administrator rights, or code running on the server or with high rights; can change or destroy data; or a signing key is within an outsider's reach.
- **HIGH**: the same, needing a signed-in user plus a condition that is likely to hold; an owner's requirement not met in a way that exposes data (a link in plain, a second factor that can be skipped); a write getting through a product meant only to read.
- **MEDIUM**: the product does something on its refusal list for its own users (internal details shown to staff); one user can degrade it for all; a refusal leaves no trace; a security control has no test that would catch its removal.
- **LOW**: a real weakness with a narrow path or small effect.

An owner's requirement that is not met is never below MEDIUM.

## 5. Confidence

| Score | Meaning | Where it goes |
|---|---|---|
| 9-10 | Ran it and saw it, or traced every step with the lines quoted. | Findings |
| 7-8 | Traced, with one assumption, which you name. | Findings |
| 4-6 | A pattern that is likely but not confirmed. | Needs checking, with what would settle it |
| 1-3 | A hunch. | Left out, unless it would be CRITICAL; then Needs checking |

If the owner asks for everything ("deep", "comprehensive"), list items from 3 upwards and mark them TENTATIVE.

**Quote the line.** Before a finding goes in, quote the file, line and text that cause it. For a race, quote both sides. If you cannot quote it, the confidence is 5 at most.

**Look for the same thing elsewhere.** When a finding is confirmed, search the whole project for the same pattern and list each place.

## 6. What to leave out

A report with five real findings is read; one with five real and fifteen theoretical is not. Leave these out, unless the exception applies:

1. "It could be overwhelmed" with no specific path. *Exception*: everything in `limits-and-logging.md` is specific and stays in, as does uncapped spending on a model.
2. A secret on disk whose protection covers the threats the owner cares about. *Still* fill in the secrets-at-rest table.
3. Hardening that is absent, with no path and no requirement behind it. *Exception*: an owner's requirement that is not met is always a finding.
4. A race with no concrete ordering of events. Make it concrete by running requests at the same moment; if you cannot show or trace the ordering, it goes under Needs checking.
5. Input checks on fields that affect nothing.
6. A known flaw in a dependency whose flawed function the product never calls: note it in the baseline, not as a finding.
7. Memory-safety worries in memory-safe languages, outside code marked unsafe.
8. Files that are only tests, fixtures, examples or local-development set-up and are not used by the real product.
9. User text in the user's turn of a conversation with a model. That is where user text goes. The finding is what a tool then does, or what the reply then reveals.
10. Missing checks in client code. The server is where checks belong; the finding is a check that exists *only* in the client.
11. Unescaped text in a log, by itself. *Exception*: unlimited size, forged entries that mislead the administrator, or secrets in the log.
12. Missing logging in general. *Exception*: refused attempts that leave no trace.
13. A request the server makes where the caller controls only the path, not the host.
14. Environment variables and command-line options set by the operator: trusted.
15. Frameworks that escape output by default: report only the places that switch it off.
16. Random ids being guessable. Do still check that the item belongs to the caller.

Also not findings: local-development containers running with high rights; dependency flaws of low rating with no known exploit; text in documentation files. A file of instructions that a model executes (a prompt, an agent skill) is not documentation.

## 7. Wording a finding

- **Title**: what happens, not the category. "Any signed-in user can read other users' questions", not "Broken access control".
- **Scenario**: a person, their starting point, the steps, what they end up with. "This pattern is unsafe" is not a scenario.
- **Smallest fix**: the least change that closes it, where it goes, and what it must not break. Not a redesign.
- **Test**: the test that would have caught it.
- **Numbers, where the finding came from running many cases**: for a check on text, how many cases were generated, how many got through, how many harmless ones were refused. For tries at a secret, how many were sent at the same moment, how many were evaluated, and the count afterwards.

In "Checked and found sound", give the reason and the evidence for each line. "Sign-in looks fine" is not an entry; "Password hashes are salted per user and slow (file:line); compared with a constant-time function (file:line)" is.
