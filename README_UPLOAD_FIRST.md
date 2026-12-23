# Phase 19 — Browser upload kit

This kit avoids GitHub Desktop and avoids the browser's 25 MiB per-file limit.

## What is inside

- Four numbered source archive parts, each below 19 MiB.
- `UPLOAD_MANIFEST.json` with the byte size and SHA-256 of every part and the complete archive.
- `.github/workflows/phase19-assemble-source.yml`, which reassembles the archive, verifies every checksum, obtains the pinned BeeWare Python iOS framework, and attempts an unsigned iOS Simulator build on GitHub-hosted macOS.

The full archive is 70,986,720 bytes. Its SHA-256 is `1cedc9a5b891b882f1dd213c4afd6fff266dcae5771857b5a700d18d561027b9`.

## Upload steps — browser only

1. Download and extract this kit on any computer.
2. Open https://github.com/vdineshprasad/BeHarvestXi-Market-Command-Center
3. Choose **Add file → Upload files**.
4. Upload all four `BeHarvestXi_Phase19_Source.partXX` files and `UPLOAD_MANIFEST.json`.
5. Also upload the `.github/workflows/phase19-assemble-source.yml` file, preserving its folder path `.github/workflows/`.
   - If folder upload does not preserve the hidden `.github` directory, create the file using **Add file → Create new file**, enter the path `.github/workflows/phase19-assemble-source.yml`, and paste the contents of the included workflow file.
6. Commit the upload to `main`.
7. Open the repository **Actions** tab and inspect **Reassemble BeHarvestXi Source and Build iPad Simulator**.

GitHub's documented browser limit is 25 MiB per file, so each part is intentionally below that limit. See https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository.

## Important

- Upload all parts and the manifest together. The workflow will stop if a part is missing or altered.
- The workflow does not alter your Mac source or its local database.
- The workflow uses a GitHub-hosted macOS runner; it does not need your Mac to run Xcode.
- This only attempts an unsigned simulator compile. It does not create an installable signed iPad app or prove device operation.
