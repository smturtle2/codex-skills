<p align="center">
  <img src="docs/assets/catalog-banner.svg" width="1200" alt="codex-skills — A growing collection for Codex.">
</p>

<p align="center">Pick the skills that fit your work. Install them individually in Codex.</p>
<p align="center"><a href="#skills">Browse skills</a> · <a href="CONTRIBUTING.md">Contribute</a> · <a href="README.ko.md">한국어</a></p>

<a id="install"></a>
<a id="skills"></a>

## Skills

Copy a skill’s install prompt below into Codex. Once installed, use `$skill-name` with your request.

<!-- skills:start -->

<p align="center">
<a href="#animation-creator">animation&#8209;creator</a> · <a href="#claude">claude</a> · <a href="#epub-translator">epub&#8209;translator</a> · <a href="#figma-cdp">figma&#8209;cdp</a> · <a href="#gomoku">gomoku</a> · <a href="#image-creator">image&#8209;creator</a> · <a href="#jev-developer">jev&#8209;developer</a> · <a href="#subtitle-creator">subtitle&#8209;creator</a> · <a href="#ui-blueprint">ui&#8209;blueprint</a> · <a href="#user-dialog">user&#8209;dialog</a>
</p>

---

<a id="animation-creator"></a>

<img src="docs/assets/catalog/animation-creator.svg" width="960" alt="animation-creator">

Build an action from distinct motion beats, using a shared character reference across generated frames.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
image-creator, animation-creator
```

[Guide](docs/skills/animation-creator.md) · [Instructions](skills/animation-creator/SKILL.md)

---

<a id="claude"></a>

<img src="docs/assets/catalog/claude.svg" width="960" alt="claude">

Exchange messages with an already-open local Claude Code session for delegated work, questions, and coordination. Inspect its history separately on demand.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
claude
```

[Guide](docs/skills/claude.md) · [Instructions](skills/claude/SKILL.md)

---

<a id="epub-translator"></a>

<img src="docs/assets/catalog/epub-translator.svg" width="960" alt="epub-translator">

Translate an EPUB into a new edition with consistent terminology and continuity across chapters.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
epub-translator
```

[Guide](docs/skills/epub-translator.md) · [Instructions](skills/epub-translator/SKILL.md)

---

<a id="figma-cdp"></a>

<img src="docs/assets/catalog/figma-cdp.svg" width="960" alt="figma-cdp">

Create and refine designs directly in a live Figma document through a shared CDP tool, with native editing and access to the actual rendered result.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
figma-cdp
```

[Guide](docs/skills/figma-cdp.md) · [Instructions](skills/figma-cdp/SKILL.md)

---

<a id="gomoku"></a>

<img src="docs/assets/catalog/gomoku.svg" width="960" alt="gomoku">

Play on a local board while Codex reads the position and chooses its own moves.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
gomoku
```

[Guide](docs/skills/gomoku.md) · [Instructions](skills/gomoku/SKILL.md)

---

<a id="image-creator"></a>

<img src="docs/assets/catalog/image-creator.svg" width="960" alt="image-creator">

Generate or edit raster images and save the returned file directly into your project, including native transparent PNGs when requested.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
image-creator
```

[Guide](docs/skills/image-creator.md) · [Instructions](skills/image-creator/SKILL.md)

---

<a id="jev-developer"></a>

<img src="docs/assets/catalog/jev-developer.svg" width="960" alt="jev-developer">

Develop Jev integrations with concrete knowledge of evidence representation, typed questions, answer semantics, and judgment composition.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
jev-developer
```

[Guide](docs/skills/jev-developer.md) · [Instructions](skills/jev-developer/SKILL.md)

---

<a id="subtitle-creator"></a>

<img src="docs/assets/catalog/subtitle-creator.svg" width="960" alt="subtitle-creator">

Create natural SRT or WebVTT subtitles from timed speech evidence. New speech recognition and audio analysis each require an explicit request or authorization.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
subtitle-creator
```

[Guide](docs/skills/subtitle-creator.md) · [Instructions](skills/subtitle-creator/SKILL.md)

---

<a id="ui-blueprint"></a>

<img src="docs/assets/catalog/ui-blueprint.svg" width="960" alt="ui-blueprint">

Generate a visual blueprint, read its design decisions, then implement the screen in the existing frontend stack.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
image-creator, ui-blueprint
```

[Guide](docs/skills/ui-blueprint.md) · [Instructions](skills/ui-blueprint/SKILL.md)

---

<a id="user-dialog"></a>

<img src="docs/assets/catalog/user-dialog.svg" width="960" alt="user-dialog">

Compose popups freely with inputs plus Markdown documents and image or document file paths, then receive the response in the originating Codex conversation.

```text
Use $skill-installer.
Repository:
https://github.com/smturtle2/codex-skills
Install from skills/:
user-dialog
```

[Guide](docs/skills/user-dialog.md) · [Instructions](skills/user-dialog/SKILL.md)

<!-- skills:end -->

## Add or improve a skill

Each folder under [`skills/`](skills/) contains a `SKILL.md` and the supporting files it needs. Usage guides live under [`docs/skills/`](docs/skills/).

See the [contributing guide](CONTRIBUTING.md) for adding, updating, or removing a skill and refreshing this catalog. Examples and custom icons are optional.
