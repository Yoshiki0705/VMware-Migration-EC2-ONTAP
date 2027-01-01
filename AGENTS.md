# AGENTS.md

VMware ESXi → Amazon EC2 + Amazon FSx for NetApp ONTAP migration path
verification (NetApp Shift Toolkit / AWS Transform).

This file is read on every turn and cannot be made conditional, so it is an
index. The material lives in `docs/agent/`, tracked in git; `.kiro/` is
gitignored and holds only a loader that says when to read what.

- [docs/agent/README.md](docs/agent/README.md) — index of project conventions,
  output standards (naming, vendor neutrality, public-output safety, JA/EN
  parity), and quality gates.
- [docs/agent/long-run-discipline.md](docs/agent/long-run-discipline.md) —
  decision records, evidence vocabulary, auditor signals, and variance-first
  measurement for long autonomous runs.
- Writing-quality criteria live in the Hub, not here:
  https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/agent/writing-quality.md

## Run the gates

```bash
make install   # .venv を固定版で用意
make ci        # gates（CI と pre-commit が呼ぶ集合）+ agent-config
```

Never commit VMware or ONTAP credentials, personal names, AWS account IDs, or
support case numbers. Details in
[docs/agent/output-standards.md](docs/agent/output-standards.md).

## Architecture diagrams (draw.io)

Generate the `.drawio` XML directly with icons embedded as
`shape=image;image=data:image/svg+xml,<base64>`. The draw.io MCP tools and the built-in
`mxgraph.aws4.*` service shapes both produce a file whose icons vanish on export. Read
[docs/agent/diagrams.md](docs/agent/diagrams.md) before touching a diagram or its builder.
Rebuild with `make diagrams`, confirm with `make diagrams-check`, and look at the exported
PNG: a valid parse says nothing about the picture.

## Immutability (WORM) features: never enable one on your own judgement

On 2026-08-06 a verification of a documented claim created an FSx for ONTAP SnapLock audit log volume of 128 MiB. The volume, its SVM and the whole file system could not be deleted for a minimum of six months. Privileged delete had already been set to `PERMANENTLY_DISABLED`, and the run produced no usable finding. The rule and the full gate are in the Hub: [Immutability (WORM) features](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/AGENTS.md#immutability-worm-features-never-enable-one-on-your-own-judgement).

- **Do not enable** SnapLock (`SnaplockConfiguration`, `AuditLogVolume`, `PrivilegedDelete`, ONTAP `snaplock` commands), snapshot locking, S3 Object Lock, Glacier Vault Lock, AWS Backup Vault Lock or EBS snapshot lock without an instruction that names the retention value and the widest scope (volume, SVM, file system, account). Verification is not an exemption: the incident was verification work.
- **A missing verification record for these features is a decision, not a gap.** They are kept at the documented tier and are not verified on live resources ([why](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/docs/agent/irreversible-features-not-verified.md)). Do not list them as a backlog item, and do not propose running them when a request says not to.
- **Through an FSx for ONTAP S3 access point**, `PutObjectRetention`, `PutObjectLegalHold`, Object Lock and Object Versioning are listed as not supported ([AWS, read 2027-01-01](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/access-points-for-fsxn-object-api-support.html)). Immutability is set on the ONTAP side.
- **Before writing "no record" about any of them**, search beyond this repository: the Hub section above, the sibling repositories and the private notes.
