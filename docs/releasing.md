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
git -C "$tap" commit -am "feat(sshfzf): update the formula to v0.2.2"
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

## The tap token

The workflow pushes to the tap with the `TAP_TOKEN` secret of this repository. Make a fine-grained personal access token whose repository access is only `dor1a/homebrew-tap` and whose permission is Contents: Read and write, then store it without putting it on the command line:

```sh
gh secret set TAP_TOKEN -R dor1a/sshfzf   # paste the token at the prompt
```

When the token expires, the workflow fails at the checkout step. Make a new one and set the secret again.
