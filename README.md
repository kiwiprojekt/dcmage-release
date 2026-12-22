# dcmage: DICOM tag editor, anonymizer and 3D viewer

**dcmage** is a DICOM workbench for editing metadata, anonymizing studies with DICOM PS3.15
de-identification profiles, and inspecting volumes in 2D and 3D. It runs in your browser, as a
desktop app for Mac and Windows, or as a self-hosted Docker container, and it processes studies on
your own machine.

[Website](https://dcmage.com) ·
[Web app](https://app.dcmage.com) ·
[Mac App Store](https://apps.apple.com/app/dcmage/id6801503415?mt=12) ·
[Microsoft Store](https://apps.microsoft.com/detail/9PPPS1QLPNQM) ·
[Documentation](https://docs.dcmage.com) ·
[r/dcmage](https://www.reddit.com/r/dcmage/)

![dcmage showing the DICOM tag tree, an MR slice and the study panel](screenshots/app-viewer.png)

This repository holds dcmage release artifacts. Right now that is the
[Docker image](https://github.com/kiwiprojekt/dcmage-release/pkgs/container/dcmage-release). The
application source is not public.

## What it does

### DICOM tag editor

Open a file and see every attribute at once, including nested sequences and private tags. Filter
by tag, keyword, VR or value, edit any element with inline VR validation, and export a derived
file. The original stays unchanged.
[Tag editor overview](https://dcmage.com/dicom-tag-editor/) ·
[Guide](https://docs.dcmage.com/guides/guide-edit-tags/)

![Virtualized DICOM tag tree with a nested sequence expanded](screenshots/tag-tree.png)

### DICOM anonymizer

Apply de-identification profiles aligned with DICOM PS3.15 (Basic, +Pixel, +Descriptors, HIPAA
Safe Harbor, Teaching, or your own rules) and review every rule before export.

- Consistent UID remapping, so one patient stays one patient across a cohort
- Date shifting that preserves intervals between studies
- Private tag handling: keep, remove or allowlist vendor blocks
- Burned-in text detection with on-device OCR, and pixel redaction regions
- Proposed face and ear redaction boxes on head CT and MR slices

[Anonymizer overview](https://dcmage.com/dicom-anonymizer/) ·
[Guide](https://docs.dcmage.com/guides/guide-anonymize/)

![Anonymize mode with the HIPAA profile selected and its applied rules listed](screenshots/app-anon.png)

### DICOM viewer with 3D MPR

Reconstruct axial, sagittal and coronal planes with synchronized crosshairs. Window/level, zoom
and measure in the same view, and switch to volume rendering.
[Viewer overview](https://dcmage.com/dicom-viewer/) ·
[MPR guide](https://docs.dcmage.com/guides/guide-mpr/)

![Axial, sagittal and coronal CT planes side by side](screenshots/viewer-viewport.png)

### Also included

- Export a series to NIfTI-1 (`.nii.gz`)
- Open a patient CD folder through its DICOMDIR
- Structured Report (SR) viewing and editing
- SHA-256 hash-chained audit log and signed integrity manifests
  ([audit trail](https://dcmage.com/dicom-audit-trail/))

## Get dcmage

| Platform    | How                                                                                   |
| ----------- | ------------------------------------------------------------------------------------- |
| Browser     | Open [app.dcmage.com](https://app.dcmage.com). Nothing to install.                    |
| macOS       | [Download on the Mac App Store](https://apps.apple.com/app/dcmage/id6801503415?mt=12) |
| Windows 11  | [Get it from the Microsoft Store](https://apps.microsoft.com/detail/9PPPS1QLPNQM)     |
| Self-hosted | Run the Docker image below                                                            |

## Docker

The image serves the static browser application on port `8080`. It is not a PACS, DICOM server,
API or database. The browser processes the DICOM files you select, the image contains no DICOM
files, and in-app feedback is disabled.

```bash
docker run --rm --publish 127.0.0.1:8080:8080 \
  ghcr.io/kiwiprojekt/dcmage-release:latest
```

Open `http://127.0.0.1:8080`.

For production, pin a version from the
[published tags](https://github.com/kiwiprojekt/dcmage-release/pkgs/container/dcmage-release) and
follow [Deploy with Docker](https://docs.dcmage.com/deployments/docker-deploy/), which covers the
hardened run flags and image signature verification. Read
[About the Docker image](https://docs.dcmage.com/deployments/docker-about/) before exposing it
beyond localhost.

## Support

- Questions and bug reports: [dcmage.com/support](https://dcmage.com/support/)
- Community: [r/dcmage](https://www.reddit.com/r/dcmage/)

## Scope

Not a medical device — for data management, not diagnosis.
See the [terms](https://dcmage.com/terms/) and [privacy policy](https://dcmage.com/privacy/).
