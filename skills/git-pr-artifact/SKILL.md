---
name: git-pr-artifact
description: Publish a report, proof of work, screenshots or an HTML page to a GitHub pull request's Artifacts tab. Use when the person asks to attach, push or publish something "as a PR artifact", or to put a PROOF.md or test report on a PR. Not for a chat or app artifact, a branch, or the PR body.
---

# PR artifact

A **PR artifact** is a document on the pull request's **Artifacts** tab: Markdown with images or videos, or a rendered HTML page. It lives on the PR, never in the repo or its branches. It comes from the `gh pr-artifact` extension (public preview). `gh pr-artifact <command> --help` is the reference for flags. This skill holds only what the help leaves out.

## Steps

1. **Find the PR.** Use the number or URL the person gave, or `gh pr view --json number,url` on the current branch. Done when you hold one PR number.
2. **Check the tool.** Run `gh extension list`. If `github/gh-pr-artifact` is missing, install it with `gh extension install github/gh-pr-artifact`. Done when `gh pr-artifact --help` runs.
3. **Shape the document.**
   - Markdown: every image or video it shows must be referenced by a relative path that starts with `./`, such as `![After](./files/after.png)`. Copy the document if its links lack the `./` (for example `sed 's#](files/#](./files/#'`), so the original stays as it is.
   - HTML: one self-contained `.html` file, published as is.
   - Pick a plain name without parentheses, such as `Proof of work` or `Test report`. Done when the file exists and every image path it references exists relative to the folder you will publish from.
4. **Publish.** `cd` into the folder that the `./` paths are relative to, then run:

   ```bash
   gh pr-artifact publish <pr> --body-file <doc.md> --name "<name>" --attach ./files/a.png --attach ./files/b.png
   ```

   Pass one `--attach` for each image or video the document references. For HTML: `gh pr-artifact publish <pr> <page.html>#<name>`. Done when the command prints `created` or `updated` with the artifact's number.
5. **Verify.** Run `gh pr-artifact view <pr> <number> --json body --jq .body`. Every image link must now point to `https://github.com/user-attachments/...`. A link left as `./...` means its `--attach` was missing or its path was wrong: fix it and publish again under the same name. Done when no `./` link is left.
6. **Report.** Give the person `https://github.com/<owner>/<repo>/pull/<pr>/artifacts/<number>`. To mention it in the PR body, link that URL. The PR body never embeds the images.

## Gotchas

- Publishing again under the same name replaces your artifact with a new version. Each version is tied to the PR's head commit at the time. To show the artifact on an older commit, pass `--commit <full sha>`.
- An artifact's type, `generic` (Markdown) or `embedded_html`, can't change. To switch, publish under a new name or delete the old one.
- `gh pr-artifact delete <pr> <number> --yes` can't be undone. Delete only when the person asks.
- An "Artifacts" tab that won't appear, or a publish refused as unavailable, usually means the account hasn't turned on the preview: profile picture → Feature preview → Pull Request Artifacts. Only the person can turn it on.
- Under a sandbox, `gh` needs network and its keyring, so run it outside the sandbox when it fails to authenticate.
