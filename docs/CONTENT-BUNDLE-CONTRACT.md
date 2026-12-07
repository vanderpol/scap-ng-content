# SCAP-NG content bundle contract

This is the distribution contract for the first shared RI/editor content
bundle. It does not change SCAP-NG 0.4.1 semantics or add scanner-only grammar.

## Roles

```text
SCAP 1.4 source
      |
      v
scap-ng-tools converter
      |----------------------|
      v                      v
authoring YAML          execution JSON
(editor input)          (RI package input)
```

The converter emits both representations. A package builder validates the JSON
against the pinned canonical schema and creates the `.scapng` package. The
editor consumes YAML for authoring and must regenerate the execution package
when a user changes it. The RI consumes only the validated execution package.

## Required provenance

Every published Benchmark mapping must record, directly or through the release
manifest:

- source archive/repository and immutable revision or digest;
- SCAP-NG Tools converter revision;
- canonical schema revision and relevant schema digest;
- Benchmark identity and authored version;
- authoring YAML digest;
- execution JSON/package digest;
- conversion/package validation status;
- applicable upstream license and notice references.

A matching outcome is not a qualification claim. Runtime qualification,
source equivalence, and SCC comparison remain separate receipts.

## Release layout

Release assets use this logical structure:

```text
content-bundle/
  manifest.json
  authoring/<benchmark-id>/<revision>/*.yaml
  packages/<benchmark-id>/<package-digest>/*.json
  packages/<benchmark-id>/<package-digest>/manifest.json
  receipts/generation-receipt.json
  receipts/checksums.txt
  notices/
```

The archive may be compressed for transport. Package member paths are relative,
normalized, and free of symlinks and traversal components. The RI performs its
normal package admission and integrity checks before installation.

The repository may track compact manifests and receipts. Large generated
content belongs in release assets or approved artifact storage, not in normal
source history.

## Compatibility

The release manifest must identify the canonical schema family and package
format. Consumers reject incompatible or unverifiable packages rather than
silently treating them as empty content or falling back to a different schema.
