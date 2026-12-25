# Sign-in and sessions

Two passes: how tries at a secret are counted, and whether a change to a user reaches what is already running.

## 1. Counting tries

### Find every place a secret is checked

Sign-in is only one. Search for the function that checks a password or code and list every caller:

- sign-in with a password;
- change password (it checks the old one);
- the second-factor code;
- set-up and enrolment codes;
- recovery codes and reset links;
- "confirm your password" before a sensitive action;
- API keys, PINs, unlock screens.

Each is a way to guess the same secret. One counted and the rest not means the secret can be guessed through the rest.

### Check the order of the steps

Sound order, per account, under one lock or one database transaction:

1. read the count; refuse if it is over the limit;
2. count this try (add one and save);
3. let go of the lock;
4. run the slow check;
5. on success, reset the count.

What goes wrong:

- **Counted after the slow check.** Fifty requests sent at the same moment all pass step 1 before any of them is counted, so all fifty get a guess.
- **Read, add one, write back, with no lock.** Two requests read the same number and write the same number; tries are lost.
- **The count kept in memory** per process, when there are several processes or restarts.
- **Counted per account only**: anyone can lock anyone out, the administrator included. **Per address only**: guesses spread across addresses are never counted. Is the address taken from a header the caller sets?

### Test it with requests sent at the same moment

Reading the code is not enough here. Against a local copy with a scratch account:

```python
import concurrent.futures as cf, json, urllib.request, urllib.error

def guess(i):
    req = urllib.request.Request(URL, json.dumps({"name": "scratch", "password": f"wrong{i}"}).encode(),
                                 {"Content-Type": "application/json"})
    try:
        return urllib.request.urlopen(req).status
    except urllib.error.HTTPError as e:
        return e.code, e.read()[:80]

with cf.ThreadPoolExecutor(50) as pool:
    print(list(pool.map(guess, range(50))))
```

Then read the stored count. **Record**: how many were sent, how many reached the slow check (the ones answered "wrong password" and not "locked"), and the count afterwards. Sound: no more than the limit were evaluated, and the count equals the number sent or the limit.

### Races and stale reads

- **With an administrator's reset or unlock.** While guesses are in flight: does a late wrong guess write back an old count and undo the unlock? Does the reset let further guesses through in the middle of an attack? Does a guess of the old password, begun before the password was reset, still sign in afterwards?
- **Read before a wait.** Find handlers that load the user or the session, then wait (a queue, a permit, the slow hash, a model call), then act on what they loaded. After the wait the user may have been blocked or given a different role. The handler must read again after the wait, or compare a version number. Sign-in itself is the first place to look: the "blocked" mark and the count are usually read before the slow check.

This part is easy to skip once the counting fault is found, because it looks like the same finding. It is not: fixing the order of counting does not fix a stale write after an unlock, or a block that arrives during the slow check.

**Record**, for each: the two lines that can run in either order (quoted), and what you ran or traced; or "there is no reset or unlock" if that is so.

### Smaller things, same pass

- The second-factor code has its own count (six digits is a million tries; without a count, minutes). Codes are used once.
- Different answers or timings for "no such user" and "wrong password" tell a caller which names exist.
- What a caller who is locked out is told, and how an administrator gets back in if their own account is locked.

## 2. Changes must reach what is already running

### List the changes and what is alive

Changes: a role change; a block or removal; a password reset; a second-factor reset or set-up; a new rule (two-step for all, a new permission); sign-out; a rotated secret.

Alive when the change happens:

- sessions and tokens: where kept, and **what was copied into them at sign-in** (role, name, permissions, "second factor passed");
- requests in progress: an answer being streamed, a job in a queue, an export;
- open connections that stay open;
- caches of permissions;
- refresh tokens, other devices, API keys;
- what the app on the user's computer remembers.

### Check each pair

- Is the role read from the session's copy, or from the user's record on each request? If copied, does the change end or update that user's sessions?
- Tokens that carry their own contents and are valid until they expire: how long is that, and is there any way to end one early?
- Does a block stop work already queued or running for that user, or only the next sign-in?

Test it: sign in as a user; from a second session change the role or block the user; use the first session on something the old role allowed. Start a long request, then block the user. **Record** both results.

### Second factor

- **Half-way sessions.** After the password and before the code, what can the session do? Every entry point must ask for a *fully* signed-in session, not for *a* session. Look for one shared check that all entry points pass through; where the check is repeated by hand, list the entry points that skip it.
- **Sessions from before the second factor.** When a user sets up a second factor, or when the rule is switched on for everyone, what happens to sessions already open? They must be ended or made to pass the second step. They must not quietly become full sessions.
- **Users with no second factor yet.** If the owner's rule is "for everyone", a user who has not set one up must be able to do nothing except set one up.
- **Who can set up or replace a factor.** If a session made with the password alone can do it, a stolen password is enough: the thief sets up their own. Set-up codes are used once, expire, and are counted.
- **After a reset of one factor, the other alone must not be enough.** After an administrator resets the second factor, can the password alone sign in and set up a new one? After a password reset, is the second factor still asked for? A reset needs something handed over by the administrator, used once.
- **Recovery codes**: stored hashed, used once, counted.

### Session basics

Token made from a secure random source; kept hashed on the server where the store could leak; an idle limit and an overall limit; ended on the server at sign-out; where the app keeps it and who else on that computer can read it.

**Record**, for each change and each live thing: reaches it or not, the file and line, and what you ran.
