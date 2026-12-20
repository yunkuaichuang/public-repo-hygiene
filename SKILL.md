---
name: public-repo-hygiene
description: Check a public repository before you push or publish it
---

# Check a public repository before you push or publish it

## Decide what must never go public

- Treat strategy lists, internal method details, sampling plans, review ratios and private product plans as private even when you intend to redact them.

- Treat a list of what you removed as private content because the list itself names the hidden material.

- Treat secrets, keys, tokens, passwords and personal data as never publishable in any file, commit message or history.

- Treat the open project and the private project as independent projects with no shared private context.

- Write public text as if the private project does not exist and never hint that material lives elsewhere.

## Scan the exact tree you will push

- List every file that will be pushed and read each file in full before the first push.

- Search the tree for secret patterns, internal names, private paths and strategy keywords and resolve every hit.

- Read the README, licence and commit messages as public text and remove any sentence that describes what was withheld.

- Keep a desensitization checklist in private notes and never commit the checklist itself.

- Push only the explicit file list you scanned and never push a whole working tree by default.

## Treat history as public forever

- Assume every pushed commit stays readable in history even after a later delete commit.

- Assume deleting a file in a new commit does not remove it from earlier commits.

- Stop and rebuild from a clean tree when private content already reached a public remote.

- Delete the tainted remote, create a fresh empty repository and push only the scanned clean tree.

- Tell the user plainly that a public delete does not erase copied history and name what was exposed.

## Verify the published result

- Open the public repository page after the push and confirm the file list matches the scanned list.

- Check the public page for the private keywords you searched and confirm zero hits.

- Confirm the README stands alone as an independent open project with no reference to private material.

- Report the public URL, the commit pushed and the checks you ran without quoting any private content.


## Alternatives for better results

- Keep the open repository in a separate directory from private notes so a bulk add cannot sweep private files in.

- Use a private repository for any draft that mentions strategy and publish a clean export only after a full read.

- Add a pre-push scan script that fails the push when a private keyword or secret pattern appears in the tree.
