name: APK.3 Cloud Builder

on:
  workflow_dispatch:
    inputs:
      job_id:
        description: "Build job ID (any text, e.g. build1)"
        required: false
        default: "build1"
        type: string

      bundle_path:
        description: "Path to Android ZIP in repo (leave empty to auto-detect)"
        required: false
        default: ""
        type: string

      package_name:
        description: "APK output file name"
        required: false
        default: "com.apk3.app"
        type: string

permissions:
  contents: read

jobs:
  build-apk:
    name: Build Android APK
    runs-on: ubuntu-latest
    timeout-minutes: 45

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Find Android ZIP
        shell: bash
        env:
          BUNDLE_PATH: ${{ inputs.bundle_path }}
        run: |
          set -euo pipefail
          echo "Repository files:"
          ls -la

          if [ -z "$BUNDLE_PATH" ]; then
            BUNDLE_PATH="$(find . -type f -name '*.zip' -not -path './.git/*' | sort | head -n 1)"
            if [ -z "$BUNDLE_PATH" ]; then
              echo "::error::No ZIP file found in the repository. Upload your Android project ZIP first."
              exit 1
            fi
            echo "Auto-detected ZIP: $BUNDLE_PATH"
          fi

          if [ ! -f "$BUNDLE_PATH" ]; then
            echo "::error::ZIP file not found: $BUNDLE_PATH"
            exit 1
          fi

          if ! unzip -t "$BUNDLE_PATH" > /dev/null; then
            echo "::error::ZIP file is broken or not a real ZIP."
            exit 1
          fi

          echo "BUNDLE_FILE=$BUNDLE_PATH" >> "$GITHUB_ENV"

      - name: Extract Android project
        shell: bash
        run: |
          set -euo pipefail
          WORKSPACE="$RUNNER_TEMP/apk3_workspace"
          rm -rf "$WORKSPACE"
          mkdir -p "$WORKSPACE"
          unzip -q "$BUNDLE_FILE" -d "$WORKSPACE"

          PROJECT_ROOT=""
          SETTINGS_FILE="$(find "$WORKSPACE" -maxdepth 8 -type f \( -name settings.gradle -o -name settings.gradle.kts \) | sort | head -n 1)"
          if [ -n "$SETTINGS_FILE" ]; then
            PROJECT_ROOT="$(dirname "$SETTINGS_FILE")"
          else
            BUILD_FILE="$(find "$WORKSPACE" -maxdepth 8 -type f \( -name build.gradle -o -name build.gradle.kts \) | sort | head -n 1)"
            if [ -n "$BUILD_FILE" ]; then
              PROJECT_ROOT="$(dirname "$BUILD_FILE")"
            fi
          fi

          if [ -z "$PROJECT_ROOT" ]; then
            echo "::error::No Android Gradle project (settings.gradle / build.gradle) found inside the ZIP."
            exit 1
          fi

          echo "PROJECT_ROOT=$PROJECT_ROOT" >> "$GITHUB_ENV"
          echo "Found project: $PROJECT_ROOT"
          ls -la "$PROJECT_ROOT"

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      # Uses the Android SDK that is already installed on GitHub's Ubuntu runner
      - name: Use preinstalled Android SDK
        shell: bash
        run: |
          set -eo pipefail
          SDK="${ANDROID_HOME:-${ANDROID_SDK_ROOT:-/usr/local/lib/android/sdk}}"
          if [ ! -d "$SDK" ]; then
            echo "::error::Android SDK not found on runner."
            exit 1
          fi
          echo "ANDROID_HOME=$SDK" >> "$GITHUB_ENV"
          echo "ANDROID_SDK_ROOT=$SDK" >> "$GITHUB_ENV"

          SDKMANAGER="$SDK/cmdline-tools/latest/bin/sdkmanager"
          echo "Using SDK: $SDK"
          ls "$SDK/platforms" || true

          # Accept licenses and add common packages (skipped if already present)
          yes | "$SDKMANAGER" --licenses > /dev/null 2>&1 || true
          "$SDKMANAGER" "platform-tools" "platforms;android-34" "platforms;android-35" "build-tools;34.0.0" "build-tools;35.0.0" > /dev/null 2>&1 \
            || echo "::warning::Some SDK packages could not be installed; continuing with preinstalled ones."

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.11.1"

      - name: Build debug APK
        shell: bash
        run: |
          set -euo pipefail
          cd "$PROJECT_ROOT"
          printf 'sdk.dir=%s\n' "$ANDROID_HOME" > local.properties

          if [ -f "./gradlew" ]; then
            chmod +x ./gradlew
            ./gradlew assembleDebug --no-daemon --stacktrace
          else
            gradle assembleDebug --no-daemon --stacktrace
          fi

      - name: Collect APK
        shell: bash
        env:
          PACKAGE_NAME: ${{ inputs.package_name }}
        run: |
          set -euo pipefail
          OUTPUT_DIR="$RUNNER_TEMP/apk3_output"
          mkdir -p "$OUTPUT_DIR"

          SAFE_NAME="$(echo "$PACKAGE_NAME" | tr -cd 'a-zA-Z0-9._-')"
          [ -z "$SAFE_NAME" ] && SAFE_NAME="apk3_app"

          APK_PATH="$(find "$PROJECT_ROOT" -type f -path '*/build/outputs/apk/*' -name '*.apk' | sort | head -n 1)"
          if [ -z "$APK_PATH" ] || [ ! -s "$APK_PATH" ]; then
            echo "::error::No APK file was generated."
            exit 1
          fi

          cp "$APK_PATH" "$OUTPUT_DIR/${SAFE_NAME}.apk"
          ls -lh "$OUTPUT_DIR"

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: APK3-Build-${{ inputs.job_id }}
          path: ${{ runner.temp }}/apk3_output/*.apk
          if-no-files-found: error
          retention-days: 7
