# Cobalt Themes

**Cobalt Light** and **Cobalt Dark** give the Send button and other primary
controls a cobalt blue fill (`#2563EB`) and tint your native chat bubbles
(`#DCEBFF` in Light, `#1B3459` in Dark) so your messages are easy to spot. The
plugin contains only theme data and runs no code.

![Cobalt Light and Cobalt Dark theme preview](images/cover.png)

## Install

In **Settings → Plugins**, search the Community marketplace for
**Cobalt Themes** by **zydtiger**. You can also install from the
same catalog with the Orca CLI.

```sh
orca plugin install zydtiger.cobalt-themes --catalog community
```

To install a specific release directly from GitHub, use its tag.

```sh
orca plugin install zydtiger/orca-cobalt-themes@v0.1.6
```

In **Settings → Appearance → Interface**:

- Choose **Cobalt Light** under **Light theme**
- Choose **Cobalt Dark** under **Dark theme**

Both themes pair together in **System** mode, or you can use either one
independently alongside Orca's built-in theme. To switch back, choose
**Built-in**.

If chat colors still match your terminal, turn off **Settings → Chat → Appearance
→ Match terminal interface**.

## Cobalt Dark preview

![Cobalt Dark theme preview](images/cobalt-dark.png)

## Customize

Edit [the Cobalt Light palette](themes/cobalt-light.json) or
[the Cobalt Dark palette](themes/cobalt-dark.json). The `--primary` token also
controls the second half of the theme preview. The `--chat-user-message` token
controls your message background.

The base colors follow Orca's built-in Light and Dark palettes. Orca uses an
opaque background for plugin-themed popovers and dialogs, so they can look
slightly different from the translucent built-in surfaces.

To test a local copy, run these commands from the repository root.

```sh
orca plugin validate . --json
orca plugin install . --json
```

## License

[MIT](LICENSE)
