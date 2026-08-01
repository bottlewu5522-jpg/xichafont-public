# xichafont

`xichafont` is an open-source Codex skill for generating pure white-background black handwritten typography image assets from Chinese, English, numbers, or mixed copy. It emphasizes naive stroke-by-stroke construction, uneven character proportions, broken baselines, balanced counter-slants, and restrained pencil-like texture.

`xichafont` 是一个开源 Codex skill，用来把中英文、数字或混合文案生成纯白底黑色手写字体素材。字体强调一笔一画的稚嫩感、自然断笔、参差长短、东倒西歪但左右倾斜平衡，以及克制的铅笔纹理。

> This is an independent community project. It is not affiliated with, endorsed by, or an official product of HEYTEA or any beverage brand. Do not use it to copy brand logos, proprietary typefaces, or complete campaign layouts.

## What It Produces

- Black handwritten typography on a pure white background
- Chinese, English, numbers, punctuation, and mixed copy
- Fine-to-medium strokes with subtle dry-pencil grain
- Natural lifted-pen gaps and incomplete joins
- Uneven stroke lengths, character sizes, spacing, and baselines
- Visibly balanced left, right, and upright character orientations
- The generated image first, followed by a reusable prompt note

## Install

Clone the public repository into the Codex personal skills directory:

```bash
git clone https://github.com/bottlewu5522-jpg/xichafont-public.git ~/.codex/skills/xichafont
```

Restart Codex if the skill does not appear immediately.

## Use

Invoke the skill with exact copy:

```text
$xichafont 黄昏时的天空，夕阳一点宛如一颗红豆。
```

## Use Without Codex

Read [references/style-guide.md](references/style-guide.md), choose the closest recipe in [references/prompt-recipes.md](references/prompt-recipes.md), replace `{copy}` with the exact text, and send the prompt to an image model.

## Repository Structure

```text
xichafont-public/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── prompt-recipes.md
    └── style-guide.md
```

## Visual References

This public repository intentionally excludes brand campaigns, third-party reference images, and private iteration examples. The reusable visual analysis and failure criteria are preserved as text.

## License

Released under the [MIT License](LICENSE).
