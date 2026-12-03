# Contributing to pr-radar

Thanks for your interest. Small, well-scoped tasks are labelled
[good first issue](https://github.com/Shreyas652/pr-radar/labels/good%20first%20issue);
bigger ones are labelled
[help wanted](https://github.com/Shreyas652/pr-radar/labels/help%20wanted).
Comment on an issue before you start, so two people don't work on the same thing.
For questions and ideas, use [Discussions](https://github.com/Shreyas652/pr-radar/discussions).

## Set up

Requires Node.js 20 or later.

```sh
npm ci
npm test
```

`npm test` compiles the TypeScript and runs the tests in `test/`. They use
fixtures, so no GitHub token is needed.

To run the CLI from your checkout:

```sh
npm run build
node dist/src/cli.js policy owner/repo
```

## Commit the build output

The GitHub Action runs from the compiled files in `dist/`, and CI fails if they
are out of date. After changing anything in `src/`, run:

```sh
npm run build
```

and commit the updated `dist/` files with your change.

## Pull requests

- Keep one change per pull request and link its issue (`Fixes #12`).
- Add or update tests for any behaviour change.
- For contribution-policy patterns in `src/policy.ts`, add tests for sentences
  that should match **and** sentences that should not, and link the real
  contributing guide each sentence came from.
- pr-radar only reads repository metadata through the API. Don't add anything
  that checks out or runs a pull request's code.
