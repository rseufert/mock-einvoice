# Contributing

Thanks for looking. mock-einvoice is the partner on the other end of an
e-invoice: it takes invoices and answers them, or sends them and takes the
answers, so that an integration can be built and tested without a network.
Everything below follows from that.

## What the project values

These are not style preferences; they decide what gets merged.

**The published rule decides.** A rule here does what its publisher's test does,
even where that is odd, and the README says where it is odd. A case that
disagrees is a failure here until the published rule shows the case to be wrong.

**Say when you are guessing.** What could not be checked against a source from
outside the project is listed under
[Known to be wrong, or not real](README.md#known-to-be-wrong-or-not-real).

**No dependencies.** The Python standard library, nothing else. This is not
negotiable: a mock you cannot install in a locked-down CI image is a mock nobody
runs.

**Refuse rather than half-implement.** What is not supported is refused by name.
Silently ignoring something is the one thing worse than not having it.

**Amounts are decimals.** There is no float anywhere, and making a value from one
is a `TypeError`.

**Other people's files stay under their own terms.** Peppol's may not be
redistributed: they are fetched for the tests by `tools/fetch_peppol.py` and are
never committed and never shipped. Anything copied in from elsewhere comes with
its licence beside it and a note of where it came from. See
[Licences](README.md#licences).

## Getting set up

Nothing to install:

```bash
git clone https://github.com/rseufert/mock-einvoice
cd mock-einvoice
python3 -m mockeinvoice --port 8100                # it is already runnable
python3 -m unittest discover -s tests -t . -v
```

Python 3.8 or newer, so avoid syntax that is newer than that. The tests start the
server on a port the operating system chooses. Without Peppol's files the tests
that need them are skipped, and say so. To run those too:

```bash
python3 tools/fetch_peppol.py
python3 -m tests.upstream                          # how the publishers' own tests came out
```

## What a good pull request looks like

- **A branch and a pull request.** `main` takes neither a push nor a merge that
  has not passed `CI passed`.
- **One change.** Small, focused pull requests are easier to take than large
  ones. If you are unsure whether something fits, open an issue first.
- **A test that could fail.** Where a publisher has a test for the rule, use that
  one. The counts of cases that agree are written out in `tests/test_upstream.py`,
  so building a rule moves a number there on purpose.
- **The README kept true.** It says what is built, what is refused and what is
  known to be wrong. A change to any of those changes it too.
- **A line in [`CHANGELOG.md`](CHANGELOG.md)**, under `## [Unreleased]`, when the
  package behaves differently.
- **No new dependencies.** See above.
- **A commit message that says what changed and why.** The why is the part a
  reader cannot reconstruct. Wrap at 72 characters.

**Merging.** The maintainer merges, after CI is green. **Squash is the only merge
method here**: one commit per pull request on `main`, so a change is reverted with
one revert and a bisect lands on a whole change. A squash writes a *new* commit,
so `git branch --merged` does not list a squashed branch; its pull request says
whether it was merged.

## Reporting a wrong rule or a wrong shape

The most useful report has the document, with anything sensitive removed, the
rule's published identifier, and what a real validator says of it beside what
this one says.

Anything that could be a vulnerability goes to [`SECURITY.md`](SECURITY.md) first,
and not into a public issue.

## Releasing (maintainer)

A release is done in one sitting by one person: merge a pull request that sets the
version and dates the section in `CHANGELOG.md`; tag that commit `v<version>`;
publish a GitHub Release from the tag. Publishing the Release runs
[`publish.yml`](.github/workflows/publish.yml), which runs the tests, builds,
refuses a tag that disagrees with the package, and uploads to PyPI through Trusted
Publishing. Running that workflow by hand uploads to TestPyPI instead. A `v*` tag
cannot be moved or deleted afterwards.

## Licence

By contributing you agree that your work is licensed under the
[MIT Licence](LICENSE), like the rest of the project.
