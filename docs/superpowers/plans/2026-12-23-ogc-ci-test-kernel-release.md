# OGC CI Test Kernel Release Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Give the CI-built diagnostic kernel a unique module release so it can coexist with the installed OGC kernel on CachyOS.

**Architecture:** Change only the calibration branch's GitHub Actions workflow. Use the same `-ogc-diag` localversion suffix in Tier 1 and Tier 2 so their artifacts and checks target the same release. Leave the merge branch unchanged.

**Tech Stack:** GitHub Actions workflow YAML; Linux kernel localversion files.

**Spec:** User approved a dedicated test release suffix after discovering the CI build currently reports `7.3.5-1-ogc+`, which collides with the installed kernel.

## Global Constraints

- Apply changes only on the `calibration` CI branch.
- Keep diagnostic counters and IRQ logs on CI branch.
- Preserve the Grace Polling merge branch without diagnostics.
- Build release suffix must be `-ogc-diag` in both jobs.

## Review Focus

- Tier 1 and Tier 2 must use identical suffixes.
- Full-build artifacts must report a distinct kernel release from installed `7.3.5-1-ogc+`.
- Push should trigger Tier 1; manual dispatch should trigger Tier 2.

---

### Task 1: Assign a unique release to CI builds

**Files:**
- Modify: `.github/workflows/kbuild.yml`

- [ ] Change both `echo "-ogc" > localversion.20-pkgname` commands to `echo "-ogc-diag" > localversion.20-pkgname`.
- [ ] Verify both jobs now use the identical suffix and the workflow diff contains no unrelated changes.
- [ ] Commit and push only to `calibration`; confirm Tier 1 starts.
- [ ] Manually dispatch Tier 2 and verify the emitted module directory has the new release suffix.
