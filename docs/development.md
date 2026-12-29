# Development and releases

## Local workflow

```bash
npm ci
npm test
npm run package
```

Tests are colocated with the modules they cover. `npm test` performs a clean compile and runs the OAuth, streaming-parser, and usage tests. `npm run package` validates the project and creates an installable VSIX.

Install the local build with:

```bash
code --install-extension grok-copilot-chat-<version>.vsix --force
```

The native fixture in `test/native/index.js` exports `run` for VS Code's extension test host. After compilation, run it with an isolated user-data directory:

```bash
code --new-window --user-data-dir /tmp/grok-native-probe \
  --extensions-dir /tmp/grok-native-probe/extensions \
  --extensionDevelopmentPath "$PWD" \
  --extensionTestsPath "$PWD/test/native/index.js" \
  --disable-extensions --disable-workspace-trust
```

It uses real VS Code response constructors with synthetic OAuth sessions and injected HTTP responses. It verifies both stream dialects, parallel calls, a follow-up turn, reasoning closure, cancellation, incomplete EOF, one 401 refresh, profile isolation, and account reconciliation. It performs no live authentication or paid inference and prints counts and pass status only.

## Shared kit

`src/kit/` is the
[copilot-chat-kit](https://github.com/copilot-chat-userland/kit) git submodule
shared by every Copilot Chat provider extension, so a fresh clone needs
`git clone --recurse-submodules` or `git submodule update --init`.
[Developing an extension](https://github.com/copilot-chat-userland/kit/blob/main/docs/extension-development.md#shared-kit)
covers bumping the kit and what belongs there instead of in this repository.

## Release workflow

User-visible changes include a Changeset:

```bash
npm run changeset
```

Merging the version pull request publishes `grikomsn.grok-copilot-chat` to the Visual Studio Marketplace and attaches the VSIX to a GitHub release. [Release workflow](https://github.com/copilot-chat-userland/kit/blob/main/docs/extension-development.md#release-workflow) covers the shared pipeline and what the package contains.

## References

The provider structure was informed by [`ltmoerdani/opencode-copilot-chat`](https://github.com/ltmoerdani/opencode-copilot-chat). The xAI OAuth implementation follows [OpenCode's xAI provider](https://github.com/anomalyco/opencode/blob/dev/packages/opencode/src/plugin/xai.ts).
