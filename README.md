# Cobalt Themes for Orca

**Cobalt Light** gives the Send button and other primary controls a blue fill
(`#2563EB`). Pale blue bubbles (`#DCEBFF`) make your messages easy to find in
native chats. The plugin contains only theme data and runs no code.

![Cobalt Light theme preview](images/cover.png)

## Install

In **Settings → Plugins**, search the Community marketplace for
**Cobalt Themes for Orca** by **zydtiger**. You can also install from the
same catalog with the Orca CLI.

```sh
orca plugin install zydtiger.cobalt-themes --catalog community
```

To install a specific release directly from GitHub, use its tag.

```sh
orca plugin install zydtiger/orca-cobalt-themes@v0.1.5
```

In **Settings → Appearance → Interface → Light theme**, choose **Cobalt Light**
under **Cobalt Themes for Orca**. You can keep **System** mode and your existing
dark theme. To switch back, choose **Built-in**.

If chat colors still match your terminal, turn off **Settings → Chat → Appearance
→ Match terminal interface**.

## Customize

Edit [the Cobalt Light palette](themes/cobalt-light.json). The `--primary` token
also controls the second half of the theme preview. The `--chat-user-message`
token controls your message background.

The base colors follow Orca Light 1.4.293. Orca uses an opaque white background
for plugin-themed popovers and dialogs, so they can look slightly different
from the translucent built-in surfaces.

To test a local copy, run these commands from the repository root.

```sh
orca plugin validate . --json
orca plugin install . --json
```

## License

[MIT](LICENSE)
