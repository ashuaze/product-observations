### 1/4

1/4 A GitHub source ZIP linked to a branch or tag can contain different code when downloaded later. Those names can point to a different commit. Reusing a link doesn't establish that two people received the same version.

https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives

### 2/4

2/4 Choose a branch archive when the task is to inspect its current code. Pin a commit ID when handing off an agreed version. The cost of fixing the version is intentional: later fixes won't arrive automatically. Either way, this is a source snapshot.

### 3/4

3/4 GitHub's 2023 compression change altered archive checksums while leaving the files inside unchanged; the change was rolled back. Current docs still allow compression to change. A fixed source version isn't a promise of identical archive bytes.

https://github.blog/open-source/git/update-on-the-future-stability-of-source-code-archives-and-hashes/

### 4/4

4/4 For download UX, distinguish 'latest source', 'source at this commit', and 'this exact package'. Record the commit for the version; keep the downloaded file and its checksum when the package bytes matter. These are different promises.
