# Changelog

## 0.2.1 — development snapshot (unreleased)

- Keep coverage unknown when a test job selects its runner through an unsupported expression, group mapping or labels without a recognizable OS. Preserve coverage from recognizable runner labels.
- Use Unicode code-point columns in SARIF and keep string separators on the correct source line.
- Distinguish package-relative imports from platform modules and handle redirected console output.
- Include localized guides in source archives and check the installed distributions in CI.
- Encode source-file locations in SARIF as relative URIs. Names containing spaces, non-ASCII characters, percent signs or fragment delimiters now resolve to the original file. Plain-text, JSON and HTML reports retain human-readable paths.
- Include the bilingual documentation and project references in the source distribution.

## 0.2.0 — development snapshot (unreleased)

- Read bounded setuptools `setup.cfg` classifiers—including comma lists, the legacy alias, interpolation capped by 1 MiB output, 10 levels, 4,096 references and 4 Mi characters processed, and safe `file:` references—when no static project or Poetry classifiers take precedence.
- Report dynamic classifiers as unresolved without executing build metadata providers.
- Keep metadata references within in-root regular-file checks and output-alias protections, including unresolved in-root references.
- Derive the SARIF driver version from the package version.
