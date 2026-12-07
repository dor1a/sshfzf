# Releasing

Work happens on `dev`. `main` only moves to a release, and every release is an annotated `vX.Y.Z` tag on `main`. The Homebrew formula lives in [dor1a/homebrew-tap](https://github.com/dor1a/homebrew-tap).

## Steps

Commit everything on `dev` first. A tag points at a commit, and pushing it runs the workflow as that commit has it, so uncommitted changes, the workflow included, are not part of the release.

```sh
git switch dev && git push origin dev &&
git switch main && git merge --ff-only dev && git push origin main &&
git tag -a v0.2.2 -m "v0.2.2" && git push origin v0.2.2 &&
git switch dev
```

The lines are one `&&` chain, so a step that fails stops the rest. A rejected `main` push leaves no tag behind.

Pushing the tag runs [`.github/workflows/tap.yml`](../.github/workflows/tap.yml). Only tags shaped `vX.Y.Z` start it. It downloads the tag's tarball, writes its URL and SHA-256 into `Formula/sshfzf.rb` in the tap, and commits that as `feat(sshfzf): update the formula to vX.Y.Z`. Then, on each Mac:

```sh
brew update && brew upgrade sshfzf
```

## When the workflow cannot run

Edit the formula with Homebrew itself. Homebrew only loads a formula from a tap you trust. Installing `dor1a/tap/sshfzf` by its full name trusts it, but on a Mac that has only tapped `dor1a/tap`, run `brew trust --formula dor1a/tap/sshfzf` first.

`brew bump-formula-pr` changes the copy of the tap that Homebrew uses, `$(brew --repo dor1a/tap)`, so commit and push from there:

```sh
brew bump-formula-pr --write-only --no-audit \
  --url=https://github.com/dor1a/sshfzf/archive/refs/tags/v0.2.2.tar.gz dor1a/tap/sshfzf
tap=$(brew --repo dor1a/tap)
git -C "$tap" commit -m "feat(sshfzf): update the formula to v0.2.2" Formula/sshfzf.rb
git -C "$tap" push origin main
```

Pull afterwards in any other clone of the tap.

## Trying `dev` before a release

The formula has a `head` on `dev`:

```sh
brew uninstall sshfzf && brew install --HEAD dor1a/tap/sshfzf   # switch to dev
brew upgrade --fetch-HEAD sshfzf                                 # pull newer dev commits
brew uninstall sshfzf && brew install dor1a/tap/sshfzf          # back to the release
```

## The tap deploy key

The workflow reaches the tap over SSH with a deploy key. Its public half is a read-write deploy key on `dor1a/homebrew-tap`, so it can write that one repository and nothing else, and its private half is the `TAP_DEPLOY_KEY` secret of this repository. The key does not expire.

Add the public half on the tap's Settings, Deploy keys page, not with `gh repo deploy-key add`. A deploy key added with `gh` belongs to the GitHub CLI's OAuth token, and GitHub deletes the key when that token is revoked. By default `gh auth logout` revokes it (gh 2.106.0; `--no-revoke` only clears the local login), as does revoking the GitHub CLI app on GitHub, and the workflow then fails at the checkout step. A key added on the page does not depend on the GitHub CLI login.

To replace the key, run the blocks below in one shell, since they share `$d`. Make a new pair and copy its public half:

```sh
d=$(mktemp -d) &&
ssh-keygen -t ed25519 -N "" -C "sshfzf tap workflow" -f "$d/key" -q &&
pbcopy < "$d/key.pub"
```

On the tap's [deploy keys page](https://github.com/dor1a/homebrew-tap/settings/keys), choose Add deploy key, give it a title such as `sshfzf tap workflow`, paste the key, tick Allow write access and save. Then check that GitHub takes the new key as the tap's:

```sh
ssh -T -F /dev/null -i "$d/key" -o IdentitiesOnly=yes -o IdentityAgent=none -o ControlPath=none -o BatchMode=yes git@github.com
```

It answers `Hi dor1a/homebrew-tap!`. `-F /dev/null` leaves out any `IdentityFile` in `~/.ssh/config`, which `IdentitiesOnly=yes` would still try. Store the private half as the secret, then remove the files and clear the clipboard:

```sh
gh secret set TAP_DEPLOY_KEY -R dor1a/sshfzf < "$d/key" &&
rm -rf "$d" && pbcopy < /dev/null
```

If the secret fails, the files stay and the block can run again.

Keep the old key until the new one has worked. Re-run the workflow of the latest tag with `gh run rerun <run-id> -R dor1a/sshfzf`: it checks out the tap with the new key and, when the tarball's SHA-256 has not changed, ends with `formula already points at vX.Y.Z` and commits nothing. Then delete the old key on the same page or with `gh repo deploy-key delete <id> -R dor1a/homebrew-tap`. The re-run only reads the tap; the new key normally writes to it for the first time at the next release.
