---
type: project-node
summary: "Writes program text with correct indentation, blocks and lists; JavaOpenSCAD uses it to write OpenSCAD scripts."
---

# codebuilder

Writes program text with correct indentation, blocks and lists; JavaOpenSCAD uses it to write OpenSCAD scripts.

It belongs to the CSG family in abstractica-org, coordinated by the private project `csgworkshop` (its `PLAN.md` and `survey/2026-12-10/base.md`).

## Where things are

- `src/main/java/org/abstractica/code/codebuilder/` — `CodeBuilder`
  (`list()`, `block()`), `blockbuilder/` (`endBlock()`),
  `listbuilder/` (`add`, `end`), `textoutput/` (`TextOutput`,
  `IndentedTextOutput`, a `StringBuilder` implementation), `impl/`.
- `.../test/TestCodeBuilder.java` — a demo `main` in `src/main`.

## Shape

Interfaces with one implementation each, behind `CodeBuilder`; output goes to a `TextOutput`.

## Known problems (survey, 2026-12-10)

- The `pom.xml` names the artifact `AbstracticaProjectTemplate` at version `1.0-SNAPSHOT`; JitPack serves it by tag as `com.github.abstractica-org:CodeBuilder:v0.1.0`.
- `.gitignore` does not exclude `target/`.
- Its `TextOutput` interface duplicates the one in CmdLine (different package).
- No tests; the demo `main` lives in `src/main`; no licence file.

This tree holds what is learned about the library as work on it
proceeds; the survey is the starting point.
