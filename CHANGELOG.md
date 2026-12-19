# Changelog

All notable changes to this repository are recorded here, in the format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The repository follows [Semantic Versioning](https://semver.org/).

Write entries in the Unreleased section below as work happens. `scripts/cut-release.py` turns that section into a dated version section when a release is cut.

## [Unreleased]

## [0.1.2] - 2026-12-18

### Added

	new file:   lang/en/docs/references/post-quantum-ssh/cross-platform-post-quantum-ssh-v0.1.0.md
	new file:   lang/en/docs/references/post-quantum-ssh/post-quantum-ssh-key-pairs-v0.1.0.md
	new file:   lang/en/docs/technical/ansible/raw-node-minimum-wisdom-v0.1.3.md

## [0.1.1] - 2026-12-03

### Added additional markdown references

### Adjusted README.me to reflect new lang dir

## [0.1.0] - 2026-12-01

### Moved en/docs to lang/en/docs

### Migrated content 

	modified:   CHANGELOG.md
	deleted:    lang/en/docs/do-one-thing-well.md
	deleted:    lang/en/docs/make-it-work-make-it-right-make-it-fast.md
	renamed:    en/docs/do-one-thing-well.md -> lang/en/docs/technical/do-one-thing-well.md
	renamed:    lang/en/docs/from-raw-node-to-infrastructure-role.md -> lang/en/docs/technical/from-raw-node-to-infrastructure-role.md
	renamed:    en/docs/make-it-work-make-it-right-make-it-fast.md -> lang/en/docs/technical/make-it-work-make-it-right-make-it-fast.md
	renamed:    en/docs/the-unix-way.md -> lang/en/docs/technical/the-unix-way.md
	deleted:    lang/en/docs/the-unix-way.md

### Added

- `en/docs/do-one-thing-well.md`, version 0.1.0: Doug McIlroy's four maxims from the foreword to the Bell System Technical Journal's 1978 Unix issue, and the later three-line summary.
- `en/docs/the-unix-way.md`, version 0.1.0: Eric Raymond's rules of the Unix philosophy, the Rule of Least Power from the W3C's Technical Architecture Group, and how uc-controller's layered convergence follows them.
- `en/docs/make-it-work-make-it-right-make-it-fast.md`, version 0.1.0: the three passes, why the order matters, how they apply to uc-controller's layers, and the trap in the second pass.
