# iOS Microsoft Intune Wrapper
This repository is a selective mirror of the following Microsoft Intune Github repositories:

* [https://github.com/msintuneappsdk/ms-intune-app-sdk-ios](https://github.com/msintuneappsdk/ms-intune-app-sdk-ios)

The purpose of this repository is to store the XCFrameworks that we *(AlphaSense)* need to integrate with and have them available as downloadable zip archives so that we can use them as a `.binaryTarget()` in a Swift Package. See [Releases](./releases) for available versions.

**Please observe** that we will remove zip archives in the downloads folder on a case-by-case basis and that you shouldn't rely on this repository for your applications. Hopefully Microsoft will update their [ms-intune-app-sdk-ios](https://github.com/msintuneappsdk/ms-intune-app-sdk-ios) repository to provide zip archives for their respective relases in the future. That update will make this repository deprecated and no longer necessary.

## Checksums

  | Framework                                     | SHA256 Checksum                                                  |
  |-----------------------------------------------|------------------------------------------------------------------|
  | IntuneMAMStatic.xcframework.zip               | `66745f5b54dea97fa76ac1ac88fbffaa1f6f2bed4dfe0115484c79976a768a12` |
  | IntuneMAMSwift.xcframework.zip                | `962e029223bf7320ba2aec26997d74bd187eff7bfa3cde7c9f85cc1a47f0a488` |
  | IntuneMAMSwiftStub.xcframework.zip            | `12ae74f5b0a05bde0dd9e19092c25838478b6ac8acc5b7dda92033a16b2e19eb` |
  | IntuneMAMTelemetry.xcframework.zip            | `ccdf43e3e5f98f48e86167465f245f87e26d6f7eca5a5a156bbe0574d4f9b659` |
  | libIntuneMAMSwift.xcframework.zip             | `1294445f95d4fccf5a77fdb8e7285b30537ad391351eec461472cf5ddc559f30` |
  | libIntuneMAMSwiftFileProvider.xcframework.zip | `769d600f28499d5d2f335390980ea0f6d8a041f658aa251808a95a6a0f47ca84` |


## Package.swift snippet

```
	targets: [
		...,
		.binaryTarget(
			name: "IntuneMAMSwift",
			url: "https://github.com/as-ahard/intune-wrapper/releases/download/v20.7.0/IntuneMAMSwift.xcframework.zip",
			checksum: "962e029223bf7320ba2aec26997d74bd187eff7bfa3cde7c9f85cc1a47f0a488"
		),
		...
	]
```