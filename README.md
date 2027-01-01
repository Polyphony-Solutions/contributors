# Polyphony contributors

Polyphony Solutions Ltd has adopted the [v1 contributor agreement](agreements/v1.md) for the three addons listed below. You can submit a signing pull request here.

## Signing process

1. Read the adopted agreement and identify who owns your contribution. For individual contributions, submit a pull request from your own GitHub account adding one declaration under `signatures/`, named with your numeric GitHub user ID. State “I agree to the Polyphony contributor agreement”, its version, its SHA-256 digest and your GitHub ID. Use the same account to open your code PR. Do not publish email addresses, postal addresses or identity documents.
2. For employer-owned work, an authorised representative submits the agreement and identifies the covered GitHub accounts. A maintainer verifies authority privately and records only the minimum public coverage details. Membership of an organisation alone does not establish authority.
3. A maintainer verifies the signing account and the agreement revision, reviews exactly which identities and capacities are covered, and merges the record separately. Corrections and withdrawals use a reviewed PR. Git history retains the acceptance evidence. Never accept an entry solely because it appears in a contributor's unmerged branch.
4. Open the code PR normally. The check considers the submitter and attributed commit authors, including co-authors. Unlinked authors need to link their commits to GitHub or seek review. An automation author needs explicit, reviewed coverage of the responsible contributor. A bot name alone does not establish coverage.

Registry changes use their own review process so a first-time contributor can sign. Acceptance here does not sign anyone up to a third party's CLA.

## Record format

Use one file per GitHub account, for example `signatures/12345.json`. Begin with `status` set to `proposed`; a maintainer sets it to `accepted` and records the verified central acceptance PR number before merging. Use `corporate` for a contributor covered by an authorised company declaration. For a bot, maintainers must separately verify its owner and the named sponsor's accepted agreement before recording coverage. Preserve the declaration in the acceptance PR. On withdrawal, set the record to `revoked`.

```json
{
  "github_id": 12345,
  "capacity": "individual",
  "agreement": "v1",
  "sha256": "<SHA-256 of the adopted agreements/v1.md file>",
  "acceptance_pr": 42,
  "status": "proposed"
}
```

Find your numeric ID with `gh api user --jq .id`. Calculate the digest with `sha256sum agreements/v1.md` on the published main branch. Paste the agreement version and digest into the declaration when opening your signing PR. If you act for a company, identify the company and your authority and list the account IDs it covers. Contact a maintainer privately if verification requires confidential documents.

## Projects

The three participating repositories are odoo-gl-account-tiles, odoo-revolut-business and odoo-rybbit under Polyphony-Solutions. Contributions intended for Odoo upstream follow Odoo’s own agreement. This registry's signing PRs are reviewed separately from code PRs.
