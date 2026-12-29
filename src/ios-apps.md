# Building and uploading iOS apps

Darling can run Apple's own Xcode command line tools, so parts of the iOS delivery chain (compile, archive, sign, export)
work on Linux. Other parts, above all everything that talks to Apple's services, **have not been made to work or have not
been tried yet**. Read the status table before you plan a release around this.

Simulator builds are covered here too; running them is described in [iOS Simulator](ios-simulator.md).

## Status

As of 26 December 2026. "Works" means the step was run successfully under Darling on an x86_64 Linux host, with Xcode 26.5
unless noted. Each was run by Darling developers on test setups, some with changes that were merged into Darling only
afterwards; nobody has yet gone through this whole page on a fresh installation.

| Step | Status under Darling |
|------|----------------------|
| Unpacking a current Xcode `.xip` with `unxip`, then using it | Not tested (the Xcode used in testing was copied from a Mac) |
| Accepting the license, `xcodebuild -runFirstLaunch` | Works |
| Downloading platforms with `xcodebuild -downloadPlatform` | Not tested |
| Unsigned device archive | Works |
| Simulator archive with ad-hoc signing | Works |
| Importing a certificate and private key, using a provisioning profile | Works |
| Device archive with manual signing (Apple Development identity) | Works |
| Exporting an IPA with method `debugging`, manual signing | Works (signature checked under Darling only; not installed on a device) |
| Signing with an Apple Distribution identity, `app-store-connect` export | **Not tested** |
| Cloud signing with an App Store Connect API key | **Not tested**, neither under Darling nor on a Mac by us |
| `altool` creating a token from an API key file | Works with a throwaway key, offline (Xcode 26.6 tool run directly, not through `xcrun`) |
| Validating an app with App Store Connect | **Not tested** |
| Uploading to App Store Connect (`xcodebuild` or `altool`) | **Not tested; no successful upload from Darling is known** |

The commands for untested steps below follow Apple's documentation and the tools' own help. Treat them as a starting
point, not as a recipe that is known to work. Reports are welcome.

## What you need to bring

- An x86_64 Linux machine with [Darling installed](build-instructions.md). Xcode's tools need Darling's Swift overlays, so
  if you build Darling yourself, see [Swift Overlays](build-instructions.md#swift-overlays). arm64 hosts have not been
  tested for this.
- Xcode, downloaded by you from [Apple](https://developer.apple.com/download/all/) with your own Apple ID. Darling does not
  ship it.
- For anything signed for a device: membership in the Apple Developer Program, and either your signing certificate with
  its private key and a provisioning profile (local signing), or an App Store Connect API key (cloud signing).
- For uploading: an app record in App Store Connect with your app's bundle identifier.
- Tens of gigabytes of free disk space.

**About the license.** Xcode and the SDKs are Apple software under the
[Xcode and Apple SDKs Agreement](https://www.apple.com/legal/sla/docs/xcode.pdf). You accept it yourself. Read it first:
it states that Apple's software is authorised to run only on Apple-branded computers running macOS. Darling on a Linux
machine is not that. Whether you may use Xcode this way is for you to determine; the Darling project cannot grant that
permission.

## Setting up Xcode

Unpack the archive in the prefix, as described under [XIP archives](installing-software.md#xip-archives). Then, inside
`darling shell`:

```bash
sudo xcode-select --switch /Applications/Xcode.app
sudo xcodebuild -license            # read the agreement, then accept or decline
sudo xcodebuild -runFirstLaunch     # installs Xcode's extra system components
xcodebuild -checkFirstLaunchStatus && echo ready
xcodebuild -showsdks
```

`xcodebuild -license accept` accepts without showing the text; that is the form used in testing. Until the license is
accepted, tools started through `xcrun` stop with the license notice (exit status 69).

## Building

Run these in the directory of your project. Use `-workspace` instead of `-project` if you have a workspace.

### Device archive

Without signing, to check that the project builds:

```bash
xcodebuild archive -project MyApp.xcodeproj -scheme MyApp -configuration Release \
    -destination 'generic/platform=iOS' -archivePath build/MyApp.xcarchive \
    CODE_SIGNING_ALLOWED=NO
```

An unsigned archive cannot be installed or uploaded as it is. Device builds cannot be ad-hoc signed; the build system
rejects that for the iOS SDK.

### Simulator build

An app for the Simulator is a different build from the one for a device. **An IPA or archive built for a device does not
run in the Simulator.** On an x86_64 host the Simulator build must contain x86_64 code (except with the
experimental [ARM64-only Simulator](ios-simulator.md#arm64-only-simulator)).

```bash
xcodebuild archive -project MyApp.xcodeproj -scheme MyApp -configuration Release \
    -sdk iphonesimulator -archivePath build/MyApp-sim.xcarchive \
    CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY=-
```

The app is then at `build/MyApp-sim.xcarchive/Products/Applications/MyApp.app`. Check its architectures with
`lipo -archs MyApp.app/MyApp`.

## Local signing

In this mode the private key is on your machine. These steps were run with an Apple Development identity.

### Import the identity and the profile

Export the certificate *with its private key* as a `.p12` file (for example from Keychain Access on a Mac). You also need
Apple's intermediate certificate that issued it, from
[Apple's certificate authority page](https://www.apple.com/certificateauthority/) (the Worldwide Developer Relations
certificate whose generation matches your certificate).

```bash
security import AppleWWDRCA.cer -k ~/Library/Keychains/login.keychain-db
security import identity.p12 -k ~/Library/Keychains/login.keychain-db \
    -P 'p12-password' -T /usr/bin/codesign
security find-identity -v -p codesigning
```

A password given with `-P` ends up in your shell history and is visible to other processes while the command runs. Delete
the `.p12` from the prefix once it is imported.

Copy the provisioning profile where Xcode looks for it, and read its name, which you need below:

```bash
mkdir -p ~/Library/MobileDevice/"Provisioning Profiles" \
         ~/Library/Developer/Xcode/UserData/"Provisioning Profiles"
cp MyApp.mobileprovision ~/Library/MobileDevice/"Provisioning Profiles"/
cp MyApp.mobileprovision ~/Library/Developer/Xcode/UserData/"Provisioning Profiles"/
security cms -D -i MyApp.mobileprovision    # prints Name, UUID, TeamIdentifier, ...
```

### Archive

```bash
xcodebuild archive -project MyApp.xcodeproj -scheme MyApp -configuration Release \
    -destination 'generic/platform=iOS' -archivePath build/MyApp.xcarchive \
    CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY='Apple Development' \
    DEVELOPMENT_TEAM=TEAMID PROVISIONING_PROFILE_SPECIFIER='Profile Name'
```

A specifier given on the command line applies to every target. If your app has extensions, set signing per target in the
project instead.

### Export an IPA

`ExportOptions.plist` for a development-signed IPA (the variant that was tested):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>                <string>debugging</string>
    <key>signingStyle</key>          <string>manual</string>
    <key>signingCertificate</key>    <string>Apple Development</string>
    <key>teamID</key>                <string>TEAMID</string>
    <key>provisioningProfiles</key>
    <dict>
        <key>com.example.MyApp</key> <string>Profile Name</string>
    </dict>
</dict>
</plist>
```

```bash
xcodebuild -exportArchive -archivePath build/MyApp.xcarchive \
    -exportOptionsPlist ExportOptions.plist -exportPath build/export
codesign --verify --deep --strict build/MyApp.xcarchive/Products/Applications/MyApp.app
```

For an App Store build (**not tested**), change `method` to `app-store-connect`, `signingCertificate` to
`Apple Distribution`, and use an App Store provisioning profile. `xcodebuild -help` lists all keys of this file.

## The App Store Connect API key

Cloud signing and uploading both can use an API key instead of your Apple ID and password. Create it in App Store Connect
under **Users and Access > Integrations**, as described in
[Apple's documentation](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api).
You get three things: the **key ID**, the **issuer ID**, and a file `AuthKey_KEYID.p8` that can be downloaded only once.

- Use a **team** key. Apple says that individual keys cannot use the provisioning endpoints.
- Cloud signing for distribution is limited to the Admin role (or the Account Holder), see the
  [Xcode 13 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-13-release-notes).
  Uploading alone needs less. Choose the lowest role that does what you need.

### Keep the key safe

Anyone who has the `.p8` file (and the two IDs) can act on your developer account with the key's role.

- Keep it out of your project directory and out of version control, and never paste it into a bug report or a log.
- Make it readable only by you: `chmod 600`.
- Darling is not a sandbox. Programs you run in Darling can read the prefix and, through `/Volumes/SystemRoot`, your
  Linux files; host programs running as you can read the prefix too. Do not keep the key in a prefix where you run
  software you do not trust.
- Revoke the key in App Store Connect if it may have leaked.

```bash
mkdir -p ~/.appstoreconnect/private_keys
chmod 700 ~/.appstoreconnect ~/.appstoreconnect/private_keys
cp AuthKey_KEYID.p8 ~/.appstoreconnect/private_keys/
chmod 600 ~/.appstoreconnect/private_keys/AuthKey_KEYID.p8
```

## Cloud signing (not tested)

With cloud signing, Apple keeps the distribution private key and signs on request. `xcodebuild` is told to use the API key
with three options, and `-allowProvisioningUpdates` lets it create or update certificates and profiles:

```bash
AUTH=(-allowProvisioningUpdates
      -authenticationKeyPath "$HOME/.appstoreconnect/private_keys/AuthKey_KEYID.p8"
      -authenticationKeyID KEYID
      -authenticationKeyIssuerID ISSUER-UUID)

xcodebuild archive -project MyApp.xcodeproj -scheme MyApp -configuration Release \
    -destination 'generic/platform=iOS' -archivePath build/MyApp.xcarchive \
    CODE_SIGN_STYLE=Automatic DEVELOPMENT_TEAM=TEAMID "${AUTH[@]}"

xcodebuild -exportArchive -archivePath build/MyApp.xcarchive \
    -exportOptionsPlist ExportOptions.plist -exportPath build/export "${AUTH[@]}"
```

with this `ExportOptions.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>       <string>app-store-connect</string>
    <key>signingStyle</key> <string>automatic</string>
    <key>teamID</key>       <string>TEAMID</string>
    <key>destination</key>  <string>export</string>
</dict>
</plist>
```

If a valid distribution certificate and matching profile are already installed, Xcode signs locally with them instead.
Cloud signing is not available with manual signing.

As an alternative to API keys, `xcodebuild` can use a developer account that is signed in. Darling has its own tool,
`darling-appleid`, for that; see its
[README](https://github.com/darlinghq/darling/blob/master/src/private-frameworks/AuthKit/README.md). Signing with an
account obtained this way has not been tested either.

## Validating and uploading (not tested)

Each upload of the same version needs a new build number. See
[Apple's overview of uploading builds](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds).

**With `xcodebuild`:** set `destination` to `upload` in the `ExportOptions.plist` above and run the same
`-exportArchive` command. `xcodebuild` then uploads instead of writing an IPA. Note that `manageAppVersionAndBuildNumber`
is on by default, so Xcode may change the build number.

**With `altool`:** export an IPA first, then:

```bash
xcrun altool --validate-app build/export/MyApp.ipa --platform ios \
    --apple-id APP-NUMBER --bundle-id com.example.MyApp \
    --bundle-version BUILD --bundle-short-version-string VERSION \
    --api-key KEYID --api-issuer ISSUER-UUID

xcrun altool --upload-package build/export/MyApp.ipa --platform ios \
    --apple-id APP-NUMBER --bundle-id com.example.MyApp \
    --bundle-version BUILD --bundle-short-version-string VERSION \
    --api-key KEYID --api-issuer ISSUER-UUID
```

`APP-NUMBER` is the numeric "Apple ID" of the app record, not your account. `altool` looks for `AuthKey_KEYID.p8` in
`./private_keys`, `~/private_keys`, `~/.private_keys`, `~/.appstoreconnect/private_keys`, or the directory named by
`API_PRIVATE_KEYS_DIR`. The options can differ between Xcode versions; check `xcrun altool --help`. (`altool` is no longer
used for notarization, but Apple still documents it for App Store uploads.)

To check only that your key file can be read and used to sign, without contacting Apple:

```bash
xcrun altool --generate-jwt --api-key KEYID --api-issuer ISSUER-UUID
```

The token it prints is a credential too; do not share it.

## Troubleshooting

| Message | Meaning |
|---------|---------|
| Xcode license notice, exit status 69 | The license has not been accepted in this prefix |
| `Ad Hoc code signing is not allowed with SDK ...` | A device build needs a real identity (or `CODE_SIGNING_ALLOWED=NO`) |
| `No signing certificate "..." found` | The identity or its intermediate certificate is not in your keychain; check `security find-identity -v -p codesigning` |
| `exportArchive No Team Found in Archive` | The archive is unsigned; archive with a team, or set `teamID` |
| `exportArchive Failed to Use Accounts` | An upload or automatic signing was requested without a usable account or API key |

If something here fails under Darling and works on a Mac with the same Xcode, please
[report it](https://github.com/darlinghq/darling/issues) with the command and its output, with keys, tokens, team and
account names removed.
