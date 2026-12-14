<!--
htcom-code fork of libxlsxwriter.
Keep the title in Conventional Commits form, e.g.
`perf(worksheet): write blank cells without attribute lists`.
Delete any section that does not apply.
-->

## What & why

<!-- What does this change do, and what problem does it solve? -->

## Type of change

- [ ] `fix` — bug fix (no new behaviour)
- [ ] `feat` — new capability or API
- [ ] `perf` — performance or memory, no change in the output file
- [ ] `docs` — documentation only
- [ ] `refactor` / `chore` / `test` / `ci` — no behaviour change

## Output

- [ ] The written XLSX is unchanged (unzipped XML compared, `docProps/core.xml` excluded), or the change in output is explained above.

## Verification

- [ ] `make` builds without warnings (`-ansi -pedantic -Wall -Wextra`)
- [ ] `make test_unit` and `make test_functional` (or `make fast_functional`)
- [ ] Code style follows upstream (`make indent`, gindent 2.2.10)
- [ ] CI on the pull request is green, including the Windows build

## Upstream

- [ ] Fork only
- [ ] Proposed upstream: <!-- jmcnamara/libxlsxwriter#N -->

## Related

<!-- Closes #N (or Refs #N when more pull requests follow) -->
