<div align="center">

<a href="https://awalhossainofficial.github.io/tazkira/"><img src="docs/assets/hero.gif" alt="A MacBook opens and the Tazkira Pill grows out of the notch, showing Subhan Allahi wa bihamdihi" width="100%"></a>

# Tazkira

**A quiet reminder to remember Allah, right at the top of your Mac.**

macOS 14+ · Free and open source · No tracking · [Try it in your browser](https://awalhossainofficial.github.io/tazkira/)

</div>

<br>

Every few minutes a small black Pill grows from the top of your screen with one short zikr, dua or durood, and its meaning in English or Bangla. Tap it once you've said it.

## Install

Open **Terminal** and paste this line:

```bash
curl -fsSL https://github.com/awalhossainofficial/tazkira/releases/latest/download/Tazkira.zip -o /tmp/Tazkira.zip && ditto -x -k /tmp/Tazkira.zip /Applications && open /Applications/Tazkira.app
```

**To update,** quit Tazkira from the moon in the menu bar and run the same line again.

<details>
<summary>Downloaded the zip from the browser instead?</summary>

<br>

Tazkira isn't signed with a paid Apple developer account, so macOS won't open it at first. Move `Tazkira.app` into Applications and run this once:

```bash
xattr -dr com.apple.quarantine /Applications/Tazkira.app
```

</details>

## Build it yourself

```bash
git clone https://github.com/awalhossainofficial/tazkira.git && cd tazkira && ./scripts/build-app.sh
```

This needs Apple's Command Line Tools (`xcode-select --install`). [`docs/working-on-tazkira.md`](docs/working-on-tazkira.md) explains the code.

## Spotted a mistake?

If the Arabic, a meaning or a reference is wrong, please [open an issue](https://github.com/awalhossainofficial/tazkira/issues). Getting these right matters more than anything else in the app.

## License

[GNU GPL v3](LICENSE). Versions up to 1.1 were released under MIT. The Arabic is set in [Amiri](https://github.com/aliftype/amiri) under the SIL Open Font License.
