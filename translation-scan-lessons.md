# Translation Scan Lessons (2026-04-14)

## Key Issue: False Positive Missing Translations
- `test -f` checks in working directory may report files as missing when they actually exist
- `git cat-file -e HEAD:path` is the authoritative check for whether a translation exists
- Both checks can return misleading results if the working tree was modified by previous agents

## Truly Missing Committee Reports (as of 2026-04-14)
- 2026-03-17-committee-reports: ALL 12 languages missing
- 2026-03-16-committee-reports: ALL 12 languages missing
- Many other article types from 2026-04-13 backward have ALL 12 missing

## Priority Queue for Next Run
1. 2026-04-13-evening-analysis (12 langs)
2. 2026-04-13-government-propositions (12 langs)
3. 2026-04-13-interpellation-debates (12 langs)
4. 2026-03-17-committee-reports (12 langs)

## Recommendation
- Use `git diff HEAD -- path` to verify changes before staging
- Pre-filter scan results by checking `git cat-file -e HEAD:path` AND `test -f`
- Don't spend agent compute on files that already match HEAD
