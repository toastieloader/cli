# Changelog

## 0.3.0

- `toastie build` writes the new binary `.tfm` container. A file built by an
  older version no longer installs or loads.

## 0.2.0

- `toastie build` writes encrypted `.tfm` files. The name is unchanged, and
  older unencrypted `.tfm` files still install and load.

## 0.1.0

- `toastie create`, `build`, `dev`, `install` and `config`.
- Standalone `toastie.exe`: no Node install required.
- Builds are checked before packing, and every build prints the SHA-256 of the
  `.tfm` it wrote so a release can be verified.
- Mods carry `@api` in their header so a loader that is too old says so.
