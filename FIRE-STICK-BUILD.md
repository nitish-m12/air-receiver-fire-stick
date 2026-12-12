# Fire Stick 2nd generation build

Upload this directory's contents (including .github and gradle/wrapper) to a GitHub repository. In Actions, select Build Fire Stick APK and Run workflow. Download the artifact ZIP and extract the signed debug APK. This is an experimental build, not a verified working receiver.

The upstream minSdk 22 and ARMv7 filter are preserved. Removed unused direct OkHttp 4.12 dependency; enabled Java API desugaring for older Android. CI checks minimum SDK and APK signature. No authentication code was changed. Upstream FairPlay and key handling contain placeholders; modern macOS mirroring may fail. Use only on a trusted local network. Local build could not run because Gradle distribution download was blocked by unavailable DNS/network. Original MIT license retained.
