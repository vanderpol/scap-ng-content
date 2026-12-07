# SCAP-NG Content

This repository publishes content converted from SCAP 1.4 sources for use by the
SCAP-NG editor and the SCAP-NG Reference Implementation (RI).

The converter in [`vanderpol/scap-ng-tools`](https://github.com/vanderpol/scap-ng-tools)
is the producer. The editor and RI are consumers of the same versioned content
release; neither repository maintains a second converted copy.

## Content forms

A content release may contain two linked representations of each Benchmark:

- **Authoring YAML** under `authoring/`: the editor-readable and editable form.
- **Authoring JSON** alongside the YAML: the converter's machine-readable
  authoring projection and round-trip/provenance reference.
- **Execution JSON** under `packages/`: the schema-validated unpacked form used
  to assemble the RI package.
- **SCAP-NG archives** under `archives/`: the `.scapng` distribution/install
  artifacts consumed by the RI.

The converter's current internal staging tree may contain a `direct-slice`
component. That is an implementation/staging name, not a Benchmark identity or
published content namespace; release packaging removes it.

The two forms are not independent sources of truth. A release manifest links
them to the same source identity, converter revision, canonical schema revision,
and generation receipt. If the editor changes YAML, it must regenerate and
revalidate the execution package before publication.

## Repository policy

Generated content is published as versioned release assets rather than being
committed as an ever-growing unversioned tree. Small manifests, receipts,
checksums, signatures, and contract documentation may be tracked here.

This repository does **not** automatically relicense source-derived content.
Every release must retain the applicable upstream source and content license
notices and identify the source archive and revision. Do not publish source
archives or generated content until redistribution has been reviewed.

## Planned release asset

```text
scap-ng-content-<release>-authoring.tar.zst
scap-ng-content-<release>-ri.tar.zst
manifest.json
generation-receipt.json
checksums.txt
signatures/
```

The authoring and RI archives are separate release assets. The authoring
archive is for editor workflows; the RI archive contains `.scapng` installation
artifacts. They share one manifest and release identity.

The RI installs the validated execution packages into its content store. The
editor opens the corresponding authoring YAML and uses the same release manifest
for provenance and package linkage.

This repository is a content distribution point, not the canonical SCAP-NG
language specification, the converter implementation, or the RI implementation.
