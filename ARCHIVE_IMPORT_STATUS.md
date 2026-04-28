# Demoforge archive import status

This repository has been initialized from ChatGPT with the consolidated prompt and README.

The full archive prepared in the conversation is `demoforge_all_files_numbered_full.zip` and contains 34 project files plus manifest, README and prompt. It includes all HTML builds, source ZIPs, audio/font test archives, and related exports.

Because the GitHub connector available here only supports text-file writes through the contents API, large binary ZIP upload is not reliable through this interface. The safest import path is to upload the ZIP or its extracted folder locally with git.

Recommended local import:

```bash
git clone https://github.com/bizc0m/Demoforge-Archives.git
cd Demoforge-Archives
unzip /path/to/demoforge_all_files_numbered_full.zip
cp -R demoforge_all_files_numbered/* .
git add .
git commit -m "import full demoforge archive"
git push origin main
```

Already pushed by ChatGPT:

- `README.txt`
- `PROMPT.txt`
- `ARCHIVE_IMPORT_STATUS.md`

Expected archive structure after full local import:

- `0.0_PROMPT_CONSOLIDATED.txt`
- `0.1_MANIFEST.json`
- all numbered HTML files `1.x_*.html`
- source ZIPs and related media archives
- `README.txt`
