## One-time setup tasks

In order to be able to release Picard, you first need to perform the following one-time setup tasks:

* Set up your Sonatype **Central Portal** account

    > NOTE: The legacy OSSRH system (`oss.sonatype.org`, `issues.sonatype.org`) was retired in 2025. Publishing now goes through the [Sonatype Central Portal](https://central.sonatype.com). Picard's `build.gradle` publishes via the `com.gradleup.nmcp` plugin (`publishAllPublicationsToCentralPortal`).

    * If you don't already have one, create a Central Portal account at [https://central.sonatype.com](https://central.sonatype.com) (you can sign in with GitHub).

    * Make sure the `com.github.broadinstitute` namespace is verified for your account/organization: [https://central.sonatype.com/publishing/namespaces](https://central.sonatype.com/publishing/namespaces). If it isn't listed, ask an existing Broad publisher to add you to the organization that owns it.

    * Generate a **User Token**: central.sonatype.com → **Account** → **Generate User Token**. This produces a username/password pair used by Gradle (below). (This replaces the old JIRA sonatype username/password.)

* Set up your signing keys

    * Install GnuPG from [http://www.gnupg.org/download/](http://www.gnupg.org/download/) if you don't already have it. A modern GnuPG 2.x is fine — **`gpg1` is no longer required**, and **ed25519 keys work** (Picard signs via the `gpg` command line using `useGpgCmd()`).

    * Add the following to your shell configuration file (e.g. `.bashrc`) so gpg can prompt for your passphrase when signing:
      ```
      GPG_TTY=$(tty)
      export GPG_TTY
      ```
      Restart the agent (`gpgconf --kill gpg-agent`) if it was already running.

    * If you don't have a key yet, generate one: `gpg --full-generate-key` (RSA 4096 or ed25519 both work). Run `gpg --list-secret-keys --keyid-format=long` and note the **key fingerprint** (40 hex chars).

    * Publish your public key to **both** keyservers that the Central Portal validates against:
      ```
      gpg --keyserver keyserver.ubuntu.com --send-keys YOUR_KEY_FINGERPRINT
      gpg --keyserver keys.openpgp.org     --send-keys YOUR_KEY_FINGERPRINT
      ```
      > IMPORTANT: The Central Portal looks the key up on **keys.openpgp.org** — if the key is only on keyserver.ubuntu.com, the deployment fails with "Could not find a public key by the key fingerprint". keys.openpgp.org serves the key material by fingerprint immediately on upload (no email verification needed for signature checks).

    * NOTE: If `--send-keys` fails with 'Network is unreachable':
        * Add the line `standard-resolver` to `~/.gnupg/dirmngr.conf` (create it if needed).
        * `killall dirmngr`
        * Retry the `--send-keys` command.

* Set up your credentials in gradle

    * Open `~/.gradle/gradle.properties` in a text editor (creating it if necessary).

    * Add the following lines (values from your Central Portal **User Token**):
        ```
        sonatypeUsername=YOUR_CENTRAL_PORTAL_TOKEN_USERNAME
        sonatypePassword=YOUR_CENTRAL_PORTAL_TOKEN_PASSWORD
        ```

    * If you have more than one secret key, tell Gradle which one to sign with:
        ```
        signing.gnupg.keyName=YOUR_KEY_FINGERPRINT
        ```
      (The old `signing.keyId` / `signing.password` / `signing.secretKeyRingFile` properties are no longer used — `useGpgCmd()` signs through the gpg agent, which handles the passphrase via pinentry/`GPG_TTY`.)

    * Save the file.

* Ensure you have sudo access to picard on picard02.

    * ssh to picard02
    * `sudo -u picard -i echo ok` should print `ok`.
    * If you don't have access, contact one of the other picard developers.

## Releasing Picard

After you've performed the one-time setup steps above, here's what you need to do each time you want to release Picard:

* Before releasing, make sure that tests are passing on master (GitHub Actions).

* In your git clone of Picard, save any uncommitted work and run `git checkout -f master`. `git diff HEAD` should produce no output.

* Run `git pull --ff-only` and confirm the top commit matches `https://github.com/broadinstitute/picard/commits/master`.

* Run `./gradlew clean`.

* Decide on a version number (loose semantic versioning: bump the third number for bug-fix releases, the second for significant new features, the first for major breaking changes).

* Tag the release: `git tag -sa VERSION_NUMBER` (signed). Enter the version number as the tag message. `git describe` should now print the new version.
    > For the tag signature to show "Verified" on GitHub, the tagger email must be a real, verified email on your GitHub account that is also a uid on your signing key (a `users.noreply.github.com` address cannot be verified). If your account blocks command-line pushes that expose your email, either use a verified real email for the tag or accept an unverified tag.

* Push the tag: `git push origin VERSION_NUMBER`.

* **Publish to Maven Central (Central Portal):**
    ```
    ./gradlew publishAllPublicationsToCentralPortal -Drelease=true
    ```
    This builds, signs, and uploads the deployment to the Central Portal. Because Picard uses `publishingType = "AUTOMATIC"`, a successful validation **auto-publishes** — there is no manual "close/release" step anymore.

* Monitor the deployment at [https://central.sonatype.com](https://central.sonatype.com) → **Deployments**. It moves `PENDING → VALIDATING → PUBLISHING → PUBLISHED`. If it shows **FAILED**, open it for the reason (most common: signature key not found on keys.openpgp.org — see setup above).

* Wait ~10–30 minutes for it to sync to Maven Central. Verify by navigating directly to the coordinates, e.g. `https://repo1.maven.org/maven2/com/github/broadinstitute/picard/NEW_VERSION/` (this is usually available before it appears in search).

* Write release notes and create the GitHub release:
    * Go to [https://github.com/broadinstitute/picard/releases](https://github.com/broadinstitute/picard/releases) → **Draft a new release** → choose the tag you pushed.
    * Click **Generate release notes** to auto-produce the "What's Changed" list (with `@author in #PR` attribution) and "New Contributors". Add a short summary of the major changes on top, including any dependency upgrades and behavior changes.
    * Build the GitHub artifact: `./gradlew -Drelease=true clean shadowJar`.
    * Attach `build/libs/picard.jar` under Assets.
    * Click **Publish release**.

* Verify everything looks right on the releases page and that the artifact is on Maven Central.

* Once the release is on the GitHub releases page, ssh into picard02 and run:
  ```bash
  sudo -u picard -i /seq/pipeline/gppipeline-devtools/current/release_picard_public NEW_VERSION
  ```

* Run `./build_push_docker.sh VERSION_NUMBER`. If it fails pushing at the very end, run: `docker push us.gcr.io/broad-gotc-prod/picard-cloud:NEW_VERSION`.

* Run `./gradlew updateGhPages` to publish updated documentation to [https://broadinstitute.github.io/picard/](https://broadinstitute.github.io/picard/).

* Update the picard version in picard-private's build.gradle, and release picard-private.
