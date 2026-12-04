# Osysharp.Diff — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `DiffChangeText(…)` → `DiffFile.ChangeText(…)`
  - `DiffFoldKey(…)` → `DiffRow.FoldKey(…)`
  - `DiffPathOfFile(…)` → `DiffFile.PathShown(…)`
  - `DiffRows(…)` → `DiffRow.OfFiles(…)`
  - `DiffRowsOfText(…)` → `DiffRow.OfPatch(…)`
  - `DiffWithKey(…)` → `DiffRow.Opened(…)`
  - `DiffWords(…)` → `DiffWordPair.Compare(…)`
  - `ParseDiff(…)` → `DiffFile.Parse(…)`
- No longer public, so a project cannot call them: `DiffCopyLine(…)`, `DiffFoldText(…)`, `DiffHeaderPath(…)`, `DiffPathOf(…)`, `DiffRangeCount(…)`, `DiffRangeStart(…)`, `DiffSpansOf(…)`, `DiffTextLines(…)`, `DiffTokens(…)`, `DiffWordTokenCap()`. They are the package's own now.
- Moved, and the package's own now (`internal`; only `DiffRow` and `DiffView` read them): `DiffNumberDigits(…)` (now `DiffRow.NumberDigits`), `DiffSplitRows(…)` (now `DiffRow.Split`), `DiffWordBudget()` (now `DiffRow.WordBudget`).
- `DiffCode` is `internal` now: only `DiffView` draws it.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Diff@2;`, then the calls above.
