# Contributing

## Start with an Issue

To suggest an enhancement, open an issue describing what you want to change
and why. Most requests start in the affected repository. You can also use
the [enhancement form] here.

Maintainers triage the issue and assign owners. Once they mark it
`triage/accepted`, follow the issue's project status and milestone to plan
the work in the affected repository.

[enhancement form]:
https://github.com/praxis-proxy/enhancements/issues/new?template=enhancement.yml

## When Maintainers Request a Proposal

Most enhancements need no written proposal. If maintainers add
`triage/needs-proposal`, follow the [proposal process] before implementation.

1. Fork this repository and copy the [proposal template] to
   `proposals/<5-digit-issue-number>_<kebab-case-slug>.md`.
2. Fill in the frontmatter. Use the original issue's full URL for `issue`,
   even if the issue is in another repository.
3. Fill in **What?** and **Why?**. Remove the **How?** section from the
   proposal file for the first pull request.
4. Open a pull request here and link the original issue. Add **How?** in a
   follow-up PR once you and the maintainers agree on the direction.

[proposal process]: docs/process.md
[proposal template]: proposals/template.md

## Pull Request Gates

Read the [development conventions] and follow the shared [PR conventions]
when preparing a pull request.

- A maximum added lines count of production code (tests, docs, examples excluded)
- A `Signed-off-by` trailer on every commit (`git commit -s`)
- Cryptographically signed commits (GPG or SSH)
- Human authorship: commits authored or signed-off by tools are rejected
- Conventional commit subjects (`type(scope): summary`, ≤72 chars)

[development conventions]:
https://github.com/praxis-proxy/conventions/blob/main/docs/conventions.md
[PR conventions]:
https://github.com/praxis-proxy/conventions/blob/main/docs/conventions.md#pull-request-conventions
