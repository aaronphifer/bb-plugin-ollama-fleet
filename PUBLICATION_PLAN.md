# Publication plan — DO NOT EXECUTE without final approval

Two independent repositories, both first-public-beta version 0.6.0:
`bb-plugin-ollama-fleet`, then `bb-plugin-agent-board`. Fleet has no Agent Board
dependency. Agent Board optionally consumes Fleet >=0.6.0 and Redteam's public
observability contract. No npm publication is required for Git installation.

## Before approval

1. Choose the public GitHub owner and fill repository/homepage/bugs fields.
2. Enable/confirm a private vulnerability reporting destination and update SECURITY.md.
3. Review screenshot selection; record that physical Android verification was not available.
4. Resolve Agent Board historical private identifiers: publish a reviewed clean-history
   export, not the existing canonical branch history. Keep the original local repository intact.
5. Review exact final SHA/tree, public identity, release notes and target repositories.
6. Run final artifact/secret/link checks after those metadata changes; commit locally.

## Commands that WOULD publish — templates only

These commands are intentionally not executable until OWNER and the reviewed
source paths/SHAs are supplied. No owner is inferred from local Git identity.
First prepare an isolated public checkout from each reviewed source tree. This
avoids disclosing Agent Board's historical run identifiers and keeps local history intact.
Use a durable empty directory, not a temporary runtime evidence directory.

```sh
# Replace placeholders only after explicit final publication approval.
OWNER='REPLACE_WITH_APPROVED_GITHUB_OWNER'
SOURCE='/absolute/path/to/reviewed/canonical/repository'
PUBLIC='/absolute/path/to/empty/public-release-checkout'
REVIEWED_SHA='REPLACE_WITH_APPROVED_FINAL_SHA'
REPO='bb-plugin-ollama-fleet' # Repeat later with bb-plugin-agent-board.

mkdir -p "$PUBLIC"
git -C "$SOURCE" archive "$REVIEWED_SHA" | tar -x -C "$PUBLIC"
git -C "$PUBLIC" init -b main
git -C "$PUBLIC" add .
git -C "$PUBLIC" commit -m "Release 0.6.0 public beta"
# Verify tree equivalence and inspect the new public root commit before pushing.
test "$(git -C "$SOURCE" rev-parse "$REVIEWED_SHA^{tree}")" = "$(git -C "$PUBLIC" rev-parse 'HEAD^{tree}')"

cd "$PUBLIC"
gh repo create "$OWNER/$REPO" --public
git remote add origin "https://github.com/$OWNER/$REPO.git"
git push -u origin main
git tag -a v0.6.0 -m "0.6.0 public beta"
git push origin v0.6.0
gh release create v0.6.0 --repo "$OWNER/$REPO" --verify-tag   --title "0.6.0 public beta" --notes-file CHANGELOG.md
```

The public root commit SHA will differ from the local preparation SHA; its tree
must match. Do not force-push or rewrite the canonical repository. Never move a
published version tag. Prefer release-specific notes rather than the entire
changelog if additional milestones are added before release.

Publish Fleet first; repeat for Agent Board only after Fleet's URL and release
are verified. Cross-link the repositories with the confirmed URLs. Supported Git
installation then uses `bb plugin install git:https://github.com/OWNER/REPO.git@^0.6.0`.

## Optional npm channel — deferred

BB supports npm installations, but these repositories deliberately ignore dist.
An npm release needs a reviewed files allowlist, compatible build artifacts and
notices in the tarball, package-name availability/ownership, and a separate clean
npm install test. Merely running npm publish against the current tree is not approved.
After those gates and explicit approval, the command sequence WOULD be:

```sh
npm ci
bb plugin build
npm pack --dry-run
npm pack
# Review/install the exact tarball before publishing it.
npm publish ./REVIEWED-PACKAGE-0.6.0.tgz --access public
```

## BB Community submission

After both public releases exist, follow the current contracts in
https://github.com/get-bb/marketplace and the BB `submit-a-plugin` workflow.
Fork the marketplace; add one entry per independent plugin with the derived id
(`ollama-fleet`, `agent-board`), public Git semver source, category/author metadata,
vendored icon, screenshots, and PLUGIN_OVERVIEW content. Read the current entry
schema (the skill points to v2; the fetched README still references an older
schema, so verify the actual default-branch schema at submission time).
Run the marketplace's install/build/check commands and open a pull request.
Maintainers review the listing; a merge publishes marketplace metadata. No
submission PR or remote was created during preparation. Listing updates and npm
publication remain separate from this approval gate.
