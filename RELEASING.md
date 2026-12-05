# Releasing

`dist/toastie.exe` is **not** committed: it is ~100 MB, and GitHub rejects any
git file over 100 MB. It ships as a release asset instead, which is where the
download links already point
(`releases/latest/download/toastie.exe`).

1. Bump the version in `package.json` and `src/cli.js`, and add a
   `CHANGELOG.md` entry.
2. `npm run embed && npm run build:exe`
3. `./dist/toastie.exe --version` and `./dist/toastie.exe create smoke-test`
   in a scratch folder, then `toastie build` in it and delete it.
4. Tag `v<version>`, publish a release, attach `dist/toastie.exe` as
   `toastie.exe` (exactly that name: the README and every guide link to it).
5. Paste the SHA-256 into the release notes:
   `Get-FileHash dist\toastie.exe -Algorithm SHA256`.
