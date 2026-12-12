# Triplebit Apps

Triplebit Apps is a fork of the [GrapheneOS App Store](https://github.com/GrapheneOS/AppStore)
client (MIT, see [`LICENSE`](LICENSE)). It reads the Triplebit repository at
`https://apps.triplebit.org` (source at
[`triplebit/apps.triplebit.org`](https://github.com/triplebit/apps.triplebit.org)) instead of
GrapheneOS's. It needs Android 12 or later and installs as an ordinary app.

## Limitations

Certificate pinning is not enabled at this time.
The new domain is not pinned because GitHub Pages controls its certificate.
However, repository metadata is still signed and every download is hash-checked.

In the future we will move our repository to our own servers and resolve this limitation.

## Building

You need:

- JDK 21.
- [`rustup`](https://rustup.rs) with the two Android targets. The toolchain pinned in
  `ina/rust-toolchain.toml` installs itself when you run this in `ina`:

  ```sh
  rustup target add aarch64-linux-android x86_64-linux-android
  ```

- Android NDK `30.0.16248370`.
- The `ina` submodule: `git submodule update --init`.

`ina` marks some test fixtures as Git LFS files. They are not needed to build, but if your global
git configuration requires the LFS filter and `git-lfs` is not installed, the submodule checkout
fails until you install `git-lfs`.

Build a debug APK with `./gradlew :app:assembleDebug` and a release APK with
`./gradlew :app:assembleRelease`. A release build is signed only when a `keystore.properties` file
in the repository root names a keystore.

## Releasing

Published releases are built and signed only in GitHub Actions, by
[`release.yml`](.github/workflows/release.yml).

1. Make sure `versionCode` in `app/build.gradle.kts` is the number you want to release.
2. Tag that commit `v` plus that number, such as `v37`, and push the tag.
3. Review the draft release the workflow creates, then publish it.
4. Run the repository's "Import release" workflow for `org.triplebit.apps` with that tag, so the
   client can update itself.
