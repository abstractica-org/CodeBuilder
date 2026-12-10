# CodeBuilder

CodeBuilder writes program text with correct indentation, nested blocks and comma-separated lists, so that a program can generate source code that looks hand-written. JavaOpenSCAD uses it to write OpenSCAD scripts, which makes it part of the JavaCSG family's base.

This repository belongs to the CSG family in abstractica-org, coordinated by the private project `csgworkshop` (its `PLAN.md` and `survey/2026-12-10/base.md`).

## Status

**Being onboarded** — finished in November 2022 and unchanged since; it works, has no tests, and its build file still carries the name of the template it was copied from. (2026-12-10)

## Quick start

```xml
<repositories>
    <repository><id>jitpack.io</id><url>https://jitpack.io</url></repository>
</repositories>
<dependency>
    <groupId>com.github.abstractica-org</groupId>
    <artifactId>CodeBuilder</artifactId>
    <version>v0.1.0</version>
</dependency>
```

## Documentation

- [Knowledge tree](knowledge/)
- [Open decisions](decisions/)
- [For AI sessions](CLAUDE.md)

## Licence

Apache License 2.0 — see LICENSE. Copyright 2022-2026 Tog Grundtvig.
