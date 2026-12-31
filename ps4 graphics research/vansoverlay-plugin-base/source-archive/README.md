# VansOverlay source archive

This folder is populated by the **Import VansOverlay source archive** GitHub Actions workflow.

The workflow extracts the uploaded `VansOverlay-Plugin-Base.7z` archive here and preserves the archive's internal directory hierarchy. The original archive is retained under `original-archive/`.

## Import

1. Upload `VansOverlay-Plugin-Base.7z` to the repository root on the `main` branch.
2. The push automatically starts **Actions → Import VansOverlay source archive**.
3. When the workflow succeeds, the extracted project files and original archive appear here.

The archive contains third-party code and assets. Keep their original license notices and verify redistribution rights before reusing or publishing the contents elsewhere. The analysis and integration checklist in the parent folder are separate research documents; they are not substitutes for the original source.
