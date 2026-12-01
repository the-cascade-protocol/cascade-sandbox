# Contributing to cascade-sandbox

[`rulings.md`](rulings.md) records each choice a hospital makes against FHIR and SMART, and [`CLAUDE.md`](CLAUDE.md)
holds the rules a change here follows; read it before you add a test.

Report a security problem privately, by email to contact@cascadeprotocol.org, never in a public issue. The hospitals are pretend and protect nothing, so a weakness in them is not one.

## Checks

A check holds `vocabulary/people/`, the copy of the vocabulary's hand-written people, to the vocabulary's
`people/`. It reads [cascade-vocabulary](https://github.com/the-cascade-protocol/cascade-vocabulary) from the folder
`CASCADE_VOCABULARY` names, else from `cascade-vocabulary` beside this repository; `npm run people` without `--check`
copies it again.

```sh
npm run people -- --check
```

`npm run validate:data` checks every version of every record against FHIR R4 and US Core with the HL7 validator. It runs
in Docker and needs a network, so it is slow; CI runs it when a pull request touches the hospitals, the people, the
vocabulary, the source or the validator.

## Commits and pull requests

Do not put a closing keyword (`closes`, `fixes`, `resolves`) before an issue the pull request does not finish: GitHub
closes it whatever the rest of the sentence says.

A choice the hospital makes against FHIR or SMART goes in [`rulings.md`](rulings.md), with the text it follows and the
test that pins it.

## A change that spans two repositories

Nothing pins one repository to another: with no counterpart named, `contract` runs
[cascade-runtime-js](https://github.com/the-cascade-protocol/cascade-runtime-js)'s tests from its `main` over your branch,
and `people` reads the vocabulary's `main`. A change the other side must follow is two pull requests, one here and one
there, each naming the other in its description on a line of its own, with the full URL:

```
Depends-On: https://github.com/the-cascade-protocol/cascade-runtime-js/pull/123
Depends-On: https://github.com/the-cascade-protocol/cascade-vocabulary/pull/456
```

A change to a hand-written person is such a pair: the vocabulary's pull request, and one here made by `npm run people`
with that branch of the vocabulary beside this repository. The vocabulary's pull request runs this repository's check as
`npm run people -- --check`, in a checkout of it after `npm ci`, with the vocabulary under test beside it as
`cascade-vocabulary` or named by `CASCADE_VOCABULARY`. Merge the vocabulary's first, then this one: merged the other way
round, this repository's push run fails `people` and publishes no build until it is re-run.

Editing the description re-runs `contract`; re-run `check` with `gh run rerun`, and re-run either when the named pull
request changes after your checks have run.

## Licence

Apache-2.0. The generated people are synthetic, from Synthea, and carry their own notices in
[`people/NOTICE.md`](people/NOTICE.md).
