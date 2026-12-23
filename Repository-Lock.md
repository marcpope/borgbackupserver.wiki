# Repository Lock

*Available in v2.102.5 and later.*

A locked repository is left alone. BBS runs nothing on it, and the client can't reach it, until an admin unlocks it.

BBS locks a repository when a client deletes backup data in it. An admin can also lock one by hand.

This is different from [recovery point locking](Repositories#recovery-point-locking), which protects a single archive from pruning.

---

## Why it exists

A client connects to its repository with an SSH key that can only run `borg serve --append-only`. Append-only does not mean borg refuses a delete. borg accepts it, writes "this data is deleted" at the end of the repository, and leaves the data on disk. The data is gone for good when something compacts the repository from the server side.

BBS prunes and compacts from the server. So a client that had been taken over could delete its archives, and the next compact on the server would remove the data. This was reported as GHSA-j3qv-q6xh-wf9w and affects versions before 2.102.5.

borg 1.x has no option to refuse the delete. BBS now looks for it before the server does anything that would make it permanent.

## What BBS checks

BBS reads the part of the repository written since the last check. It does not need the passphrase and does not read your files. It runs:

- before every prune, compact, archive delete, repair, offsite sync and other server-side job on the repository
- after every backup
- at least once an hour

The repository is locked when:

- **The client deleted data it did not just write.** A normal backup only removes its own temporary data, such as checkpoints, and that is allowed. An archive delete, a prune run from the client, or overwritten data is not.
- **The repository key was replaced.** With `repokey` encryption the key is stored in the repository. Without it no archive can be read. BBS keeps its own copy, encrypted, and can put it back.

## What happens when a repository is locked

- Its queued and running jobs are cancelled.
- Its schedules are skipped.
- Backups, restores, prune, compact, check, offsite sync, archive delete, rename and passphrase changes are refused, in the web interface and the API.
- Its folder on the server is closed to the client's system user. A connection that is already open loses access too.
- Admins get a **Repository Locked** notification: in BBS, by email, by Apprise and as a push message, depending on what is set up. See [[Notifications]].
- A red banner on every page names the repository, for everyone who can see that client. The repository page shows the reason and the time.
- The repository, and the client it belongs to, can't be deleted from BBS.

Other repositories of the same client keep running. If you think the client was taken over, lock those by hand.

## What to do

1. **Find out what happened.** If someone ran `borg delete` or `borg prune` on the client on purpose, that is your answer. If nobody did, treat the client as compromised.
2. **Undo the deletes.** Open the repository and click **Undo deletes**. The repository goes back to how it was before the first delete. If the key was replaced, the original is put back. The repository stays locked.
   - Backups made after the delete are lost. BBS shows this before you confirm.
   - The files taken out are kept in a `.bbs-undo-<date>` folder inside the repository. Delete that folder on the server once you are sure you don't need it.
3. **Clean the client** before you let it back in. If it was compromised, rebuild it and install the agent again.
4. **Unlock.** Click **Unlock**. After an undo, BBS queues a repository check first. Wait for it to pass, then run a backup.

If the delete was intended, unlock without undoing. The next prune or compact then removes the data for good. BBS asks before it does this.

If the next backup fails with `Cache, or information obtained from the security directory is newer than repository`, look in the log for a message from BBS that names two folders to delete on the client, and delete them. BBS normally takes care of this itself after an undo.

## Locking by hand

Open the repository, find **Lock Repository** in the Maintenance card, and click **Lock**. Use it when you suspect a client, or when you want to stop everything on one repository while you look at it.

An offsite sync that is already copying when you lock by hand finishes its run. New ones don't start.

Only admins can lock, undo and unlock.

## Running borg yourself on the server

If you run `borg delete`, `borg prune` or `borg compact` on a repository by hand on the server, BBS can't tell that it was you and may lock the repository. Unlock it without undoing. To avoid it, use the prune, compact and archive delete in BBS.

## Limits

- **Repositories on remote SSH hosts are not checked.** BBS can't read their files. You can lock one by hand, which stops BBS's own jobs on it, but not someone who has the key for that host. See [Append-Only Mode on Remote Hosts](Remote-Storage#append-only-mode-on-remote-hosts).
- **The first check after updating only records where the repository is.** It does not look at what happened before. If you suspect an older delete, compare the archives in BBS with `borg list`.
- **Undo needs the data to be on disk.** It works because BBS checks before each prune and compact. Compacting by hand on the server skips that check.
- **This is detection, not prevention.** borg accepts the delete, and BBS catches it afterwards. A client can still fill the repository with new data.
- Keep a second copy. An [offsite sync](S3-Offsite-Sync) to storage with versioning or object lock protects against losing the server itself.

## API

| Endpoint | Description |
|---|---|
| `POST /api/v1/clients/{id}/repositories/{repo_id}/lock` | Lock. Optional body `{"reason": "..."}` |
| `POST /api/v1/clients/{id}/repositories/{repo_id}/undo-deletes` | Undo the client's deletes or put the key back. The repository stays locked |
| `POST /api/v1/clients/{id}/repositories/{repo_id}/unlock` | Unlock |

All three need an admin token. Repositories carry `locked`, `locked_at` and `lock_reason`. Actions on a locked repository return `409` with `"reason": "repository_locked"`.

---

## Related

- [[Security]]
- [[Repositories]]
- [[Notifications]]
- [[Remote Storage]]
