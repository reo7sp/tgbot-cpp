# Instructions for publishing release

1. In `Version.cmake`, set `TGBOT_VERSION` to the release version. Increment `TGBOT_SOVERSION` only when the shared library's ABI changes incompatibly.
2. Create a GitHub release with a tag that matches `TGBOT_VERSION` prefixed with `v`.
3. Run `git pull --tags`.
4. Run `make docs-publish`.
5. Run `make docker-push`.
6. Run `make conan-publish`.
