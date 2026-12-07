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

The converter may emit these documents below its internal
`authoring/direct-slice` staging directory. That name is not part of the
published content contract. The release builder removes the staging component.
The converter emits the authoring YAML and its equivalent authoring JSON, plus
the execution JSON used to create the package. The authoring JSON is retained
for converter/editor round-trip and provenance checks; it is not a separate RI
input. A package builder validates the execution JSON against the pinned
canonical schema and creates the `.scapng` package. The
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
  authoring/<benchmark-id>/<revision>/**/*.yaml
  authoring/<benchmark-id>/<revision>/**/*.json
  packages/<benchmark-id>/<package-digest>/*.json
  archives/<benchmark-id>/<package-digest>.scapng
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

## Separate release assets

A release publishes two content archives with one shared manifest:

- `scap-ng-content-<release>-authoring.*`: YAML, authoring JSON, and editor
  provenance;
- `scap-ng-content-<release>-ri.*`: `.scapng` package archives for RI
  installation.

The unpacked `packages/` tree is a qualification/staging form, not required in
the RI distribution archive. The two release manifests cross-reference the same
Benchmark IDs, source pins, authoring hashes, package digests, and archive
hashes.

An unsigned candidate must state `source-pinned-unverified` explicitly. A
production RI release requires CMS package signatures whose signer chains to a
trust root shipped or configured for that RI; a converter cannot silently
substitute a different certificate.
