# Building an unsigned iOS IPA

The `Build unsigned iOS IPA` GitHub Actions workflow builds the SFI iOS app on a macOS runner.

- App source: this repository's `main` branch.
- sing-box core: upstream tag `v1.14.10`, matched to the current app source.
- The workflow builds `Libbox.xcframework` from that core source before building the Xcode scheme `SFI`.
- The output is an unsigned `sing-box-unsigned.ipa` GitHub Actions artifact.

The IPA is not signed for installation. Sign it with a provisioning profile/certificate that supports the app's Network Extension capabilities before installing on a device.

GitHub Actions keeps only the latest build for this branch active; newer commits supersede older queued builds.
