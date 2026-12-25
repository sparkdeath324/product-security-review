# Updaters, installers, keys, secrets at rest, stored data

Four passes: work done with high rights; certificates, keys and tokens; secrets at rest; changes to stored data.

## 1. Updaters and installers that run with high rights

First write down two things: what runs with high rights (installer, updater, scheduled task, helper, service set-up, uninstall), and which low-rights account the product itself runs as. The product runs with low rights so that, if it is taken over, the damage stops there. Every item below is a way for that account to climb back up.

For each step done with high rights, list every path it **reads, runs, writes, deletes or changes rights on**, and who can write to that path and to each folder above it.

- **Folders the low-rights service owns.** High-rights code must not read a package, script or setting from, run anything from, or write through a folder that the service account or ordinary users can write: a download or staging folder, the data folder, the log folder, a shared temporary folder. Whoever controls the service drops a package there and the updater installs it with high rights.
- **Links and hard links.** Where a lower account can create a link, a high-rights write, delete, copy, or recursive change of owner or rights can be pointed at a system file. Check recursive commands on trees that contain files the lower account controls, and whether links are followed.
- **The bytes checked are the bytes installed.** A check by path followed by a second open of the same path leaves a gap in which the file is swapped. Sound: copy into a folder only the high-rights account can write, check that copy, install that copy. Where does the expected hash or signature come from? One that sits beside the package, or arrives over the same channel, proves nothing: whoever replaces one replaces both. Is the signature checked against a key built into the updater? Is an older signed version refused? Does unpacking refuse `../`, absolute paths and links inside the archive? Does the updater run a script that came in the package?
- **A rollback that depends on the new version working.** If the new program has to start, or a script shipped in the new package has to run, before the old one is put back, then a broken update cannot be undone. The old updater should do the putting back, from a copy kept where the service cannot write.
- **A script that fails half-way.** No stop-on-error; steps that cannot be run twice; the service stopped and then a failed step leaves it down; rights loosened "for a moment" and never tightened because the script died first. After a failure at each line, what state is left, and is it safe?
- **What the service account can get back by itself.** After set-up, can the service account write its own program files, its settings, its service definition, the updater's script, a scheduled task, or a folder on a search path used by high-rights code? Then it can change what runs with high rights next time. Check ownership after every recursive change of owner.
- **What is open before the first lock-down.** Between the start of the install and the tightening of rights: listening on every address with a default password; a set-up page that the first visitor can use; files made readable by everyone and restricted afterwards (the secret was readable in between). Create with tight rights from the start.
- **Where updates come from**: the link, who can publish, whether the source is set in a file the service can write.

Read the script for what it intends, then, if you can install on a test machine, look at the result (`ls -l`, `stat`, `icacls`, `Get-Acl`, `systemctl cat`). If you cannot, each of these is a check for the owner under "not run on the real platform".

**Record**, per high-rights step: the path, who can write it, the line.

## 2. Certificates, keys and tokens

Make one table. A row per certificate, key, token and service password:

| What it is for | Where the private half lives | Who can reach it | How it was made | Expires / how renewed | What stops working that day | How it is replaced if it leaks |
|---|---|---|---|---|---|---|

Fill "who can reach it" properly:

- on the computer: which accounts can read the file or the store;
- in the repository, the installer or the app itself (a private key or shared secret inside an app that is handed out is held by every user);
- **through the build pipeline**: who can push a tag, who can change a workflow file, who can approve a release, who can read the pipeline's secrets, and which third-party steps run with those secrets in reach. If pushing a tag starts a job that signs a release, everyone who can push a tag can sign anything.

Checks:

- **Renewal and the day it expires.** Read the real dates (`openssl x509 -noout -enddate -in <file>`). Who renews, and is it written down? On that day: does the app refuse to connect, do updates stop verifying, do sessions die, or, worse, does some code path switch checking off so things keep working?
- **A self-made certificate: trusted root on every computer, or built into the app?** A root added to a computer's trust store is trusted by every program on it for every site, so whoever holds its private key can pose as any site to those computers. Check whether it is a certificate authority at all, whether it is limited to certain names, where its private key is, and whether the key is destroyed after signing. Building the certificate (or its key's fingerprint) into the app limits the trust to that one connection, but needs a way to renew: a second fingerprint shipped ahead of time, or a signing key you keep. Say which the product does and what follows from it.
- **A certificate built into the app.** The app then accepts that certificate and no other. How many are built in? With one, the day the server is replaced or its certificate renewed shuts out every installed app, and the app's own updater with them. Can the private key of the certificate in use move to a replacement server, or is it tied to the old one? The sound pattern builds in a spare whose key is kept somewhere else, and has a written way to ship the next certificate before the current one ends. Check that the build refuses a file with a private key in it, and that the name in the certificate is still checked.
- **A pinned key and the updater.** If the updater checks updates with a key built into it, replacing that key needs an update. Is there a way out?
- **Tokens and signing secrets**: made per install, or a default in the code? Compared in constant time? Do they appear in logs or addresses? Does changing one end existing sessions?
- **Database accounts**: is the product's account also an administrator of the database? Who can read the connection settings?

**Record** each cell with a file and line or a command and its output. An empty cell is "could not check".

## 3. Secrets at rest

For each stored secret (settings file, database column, key store, environment file, pipeline secret) and each protection around it, say which threat it covers and which it does not. Never write "encrypted" without saying against whom.

| Protection | A copied file (backup, support bundle) | A stolen disk | Another account on the same computer | The service itself, taken over | An administrator |
|---|---|---|---|---|---|
| File rights | no | no | yes | no | no |
| Encryption with the key beside the data or in the code | no | no | no | no | no |
| Encryption tied to the user account by the operating system | yes | yes, if the account's own secret is not on the disk in usable form | yes | no | no |
| Encryption tied to the machine by the operating system | yes | only if the machine key is not recoverable from the same disk | no: any program on the machine can ask | no | no |
| Whole-disk encryption | no (while running) | yes, when powered off | no | no | no |
| Slow salted hash (passwords) | as strong as the password | same | same | same | same |

Use the table as a starting point and check the actual mechanism in its documentation. Then compare with what the owner is worried about. A protection that covers that threat is sound. One described as more than it is ("the settings are encrypted", with the key in the same folder) is a finding.

Also follow the secret after it is read: logs, error messages, command lines (visible to other accounts on some systems), temporary files, crash reports, backups.

**Record**, per secret: where, which protection, the row of the table that applies, the evidence.

## 4. Changes to stored data must keep the previous version working

Putting an update back is the emergency move. If the previous program cannot run on what the new one left behind, the update cannot be put back, and under pressure people switch checks off to get going again.

Find what the change alters in stored data: database structure, the format of a settings file, how passwords or secrets are stored, the format of sessions or tokens, the names of keys, new allowed values, the shape of saved history.

Ask of each: after the new version has run once, does the previous version still start and work?

- a column dropped or renamed; a rule tightened;
- data re-encrypted or re-hashed in a form the old version cannot read (after putting it back, nobody can sign in);
- a new value the old code does not expect; a settings key the old version rejects;
- a "migrated" mark that makes the old version refuse to start;
- a table made with "create if it does not exist" whose columns have since changed, with the change guarded by a version number that an earlier build already set. The new shape is then never applied and every write fails. Check against data left behind by every build that ever ran on real data, test and trial builds included, and not only against the last release.

And the other way round: which security changes does putting it back undo? An old version that ignores a new "blocked" or "second factor required" column lets those users in again. Data that a fix cleaned may come back.

The sound pattern adds first and removes in a later release, with the old version tolerant of things it does not know, and a backup taken (and a restore tried) before the change.

**Record**: each change, the answer for the previous version, and how you know (ran the old version on changed data in a scratch copy, or traced; if traced, add a check for the owner).
