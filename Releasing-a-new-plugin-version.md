## How to release a new version of the plugin - checklist

The automation depends on the `CERTIFICATE_CHAIN`, `PRIVATE_KEY`, `PRIVATE_KEY_PASSWORD` and `PUBLISH_TOKEN` secrets. These were created per https://plugins.jetbrains.com/docs/intellij/plugin-signing.html


1. Update the `pluginVersion` property in `gradle.properties`
2. Update `CHANGELOG.md`. Change the `[Unreleased]` version to `[$version]` (including the square brackets) where `$version` is the version you're releasing, and add an empty `[Unreleased]` section. See https://github.com/smallrye/smallrye-graphql-client-intellij-plugin/pull/9 for example
3. Create a git tag for the version and push it
4. Create a release (using the GitHub release mechanism)
5. Creating a release triggers the release workflow, so check https://github.com/smallrye/smallrye-graphql-client-intellij-plugin/actions/workflows/release.yml to see if it goes through
6. If the release workflow fails and you need to apply some changes in the repo before retrying, you need to delete the release and tag, and then create them again
7. In a separate commit, re-introduce the `[Unreleased]` section in that was removed in step 2 (it can be empty now) and push this into the repo, so we can gradually add new change notes there as they appear. The CI also seems to require this version to be present.


