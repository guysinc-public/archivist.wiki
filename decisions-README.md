# Decisions

Choices that are expensive to reverse, with the reasoning that produced them.
Recording the reasoning matters more than recording the choice: a decision whose
justification is written down can be re-examined when the circumstances change,
and one whose justification is lost can only be defended or abandoned.

## Format

Each record states the **context** that forced a choice, the **decision**, and
its **consequences** — including the ones we would rather not have. Records are
immutable once merged. A decision that changes is *superseded* by a new record
rather than edited, so the history of the design stays legible.

## Index

| # | Decision | Status |
|---|---|---|
| [0001](decisions-0001-regenerate-from-scratch) | Regenerate repository metadata from scratch, with a metadata sidecar | Accepted |
| [0002](decisions-0002-signing-key-handling) | CI holds a signing subkey; the primary stays offline | Accepted |
| [0003](decisions-0003-s3-compatible-storage) | Target S3-compatible storage; special-case no provider | Accepted |
| [0004](decisions-0004-single-suite-in-v0-1) | One suite in `v0.1`, but `suite` is a required field | Accepted |
| [0005](decisions-0005-cli-first-action-wrapper) | The CLI is the product; the Action is a thin wrapper | Accepted |
| [0006](decisions-0006-identity-from-control-stanzas) | Package identity comes from control stanzas, never filenames | Accepted |
| [0007](decisions-0007-docs-in-repo-mirrored-to-wiki) | `docs/` is the source of truth; the wiki is generated | Accepted |
| [0008](decisions-0008-tool-owns-install-snippet) | `archivist` generates the install snippet | Accepted |
| [0009](decisions-0009-openpgp-library-not-gpg) | Sign with a Go OpenPGP library, not by invoking `gpg` | Accepted |
| [0010](decisions-0010-object-storage-sdk) | Use `aws-sdk-go-v2` for object storage | Accepted |
| [0011](decisions-0011-valid-until-is-opt-in) | `Valid-Until` is opt-in and unset by default | Accepted |
| [0012](decisions-0012-metadata-sidecar-format) | The metadata sidecar format | Accepted |
| [0013](decisions-0013-deb-decompression-support) | Decompress control archives in-process: gzip, xz and zstd | Accepted |
| [0014](decisions-0014-no-generated-landing-page) | `archivist` does not generate `index.html` | Accepted |
