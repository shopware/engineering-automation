# Engineering automation

Shared automation for Shopware repositories.
Each piece lives here once, so every repository uses the same version instead of keeping its own copy.

There are no components yet. This page describes how the repository is organized.

## Layout

Every component has its own top-level folder.
A component is self-contained: it has its own README, its own tests and its own version.

```text
<component>/
  README.md     What it does, its inputs and outputs, and an example
  action.yml    Present if the component is a GitHub Action
.github/        CI for this repository itself
```

Nothing is shared between components.
If two components need the same code, each one keeps its own copy until a third one needs it too.

## Using a component

Reference a component by commit SHA and name the release tag in a comment:

```yaml
- uses: shopware/engineering-automation/<component>@<commit-sha> # <component>/v1.2.0
```

Do not reference `@main`.
`main` changes with every merge, so your CI would run code that nobody on your team has looked at.
A pinned commit only changes when you change it. Dependabot can keep the pin up to date for you.

## Versions and releases

- Every component has its own version. Tags look like `<component>/v1.2.0`.
- A tag never moves and is never deleted. The repository enforces this.
- The maintainers create a release from a commit on `main`. Never release two components from the same commit: Dependabot could then move a pin to the wrong component.
- A change that breaks existing callers gets a new major version.

## Contributing

- Every change goes through a pull request. A maintainer has to approve it.
- Pull requests are squash-merged. The pull request title becomes the commit message, so write it as `<type>(<component>): <what changes>`, for example `fix(<component>): handle empty input`.
- A new component is a new top-level folder with a README.
- CI checks all workflows and actions with [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://docs.zizmor.sh/).

The code in this repository runs in the CI of other repositories. Three rules follow from that:

1. Pin every third-party action to a commit SHA.
2. Ask for the smallest set of permissions that works. Start from `contents: read`.
3. Never run code from a pull request in a job that has secrets or write access.

## Maintainers

`@shopware/product-cc-eng-leads`

## License

[MIT](LICENSE)
