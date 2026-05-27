# Mythology Prompt Generator

Professional-grade AI image prompts for Chinese mythological figures. Built for Midjourney, Nano Banana, Seedream, and other AI image generators.

## Features

- **7-layer prompt structure**: Subject → Attire → Weapons → Mount → Setting → Lighting → Technical
- **Historically accurate**: Researches deity details before generating
- **Dual output**: Chinese reference version + English copy-paste version
- **Anti-mistake rules**: Automatically fixes common AI errors (whips drawn as flexible, tridents instead of lances)

## Install

```bash
git clone https://github.com/taoken-MAX/mythology-prompt.git ~/.claude/skills/mythology-prompt
```

## Usage

```
/mythology-prompt 杨戬
/mythology-prompt 孙悟空
/mythology-prompt 哪吒
/mythology-prompt 赵公明
```

## Output Standard

Every prompt includes:

| Layer | What |
|-------|------|
| Camera | Ultra-wide, worm's-eye, composition diagonals |
| Subject | Facial detail, distinguishing marks, expression |
| Attire | Headwear, armor layers, materials + wear patina |
| Weapons | Grip, proportion, edge detail, optical effects |
| Mount | Anatomy, fur/scale subsurface, eye glow |
| Setting | Architecture, atmosphere, floating debris |
| Lighting | 6-source: key, rim, bounce, volumetric, point, particle |
| Color | Percentage ratios + color grade |
| Material | Anisotropic metal, silk SSS, skin pores, volumetric |
