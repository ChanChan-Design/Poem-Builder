# POEM Windows Builder

This public repository contains build orchestration only. The POEM application source code and runtime/model assets remain in the private `ChanChan-Design/Poem` repository.

## Run a Windows installer build

1. Open the **Actions** tab.
2. Select **POEM 1 Windows Installer**.
3. Choose **Run workflow** on the `main` branch.
4. Wait for the Windows build and install/uninstall smoke tests to finish.
5. If successful, open the run's **Artifacts** section and download `POEM-1-Windows-Installer`.

The workflow checks out `release/Poem-1-batch-80-40` from the private source repository using the `POEM_PRIVATE_REPO_TOKEN` Actions secret. Story Context targets 80 segments (24,000 source characters), and Translation targets 40 segments (16,000 source characters), with sentence-group boundaries preserved. The token should be fine-grained and read-only, scoped only to the private `Poem` repository.

The installer is uploaded only as a one-day workflow artifact. It is **not** published to a public release or committed to this repository.

Do not commit source code, model files, runtime binaries, credentials, or installer outputs to this repository.
