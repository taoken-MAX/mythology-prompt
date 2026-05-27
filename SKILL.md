---
name: mythology-prompt
description: Generate professional-grade AI image prompts for Chinese mythological figures with 7-layer structure, historical accuracy, and cinematic quality. Use when user wants to create an image prompt for a Chinese deity, immortal, or mythological character.
---

# Chinese Mythology Prompt Generator

Generate high-quality AI image prompts for Chinese mythological figures using a
professional 7-layer prompt structure. Every prompt follows the same rigorous
standard: multi-source lighting, material physics, cinematic composition, and
historically accurate visual details.

## Prompt Standards (Non-Negotiable)

Every generated prompt MUST include all of:

1. **Subject**: Face, skin, hair, expression, distinguishing marks (third eye, etc.)
2. **Attire**: Headdress, armor layers, robes, belt, boots — with materials + wear
3. **Weapons/Implements**: Grip, proportion, materials, edge details, optical effects
4. **Mount/Companion**: If applicable — anatomy, fur/scale texture, eye glow
5. **Setting**: Architecture, ground surface, atmosphere, floating elements
6. **Lighting**: Six-source system — key, rim, bounce, volumetric, point, particle
7. **Technical**: Camera angle, composition, color ratio, material physics, parameters

## Workflow

1. **Receive** deity name from user
2. **Research** the figure via WebSearch for historically accurate details
3. **Generate** Chinese reference version (for user understanding)
4. **Generate** English compact version (for copy-paste, under 1000 chars)
5. **Confirm** with user, iterate on any wrong details

## Output Format

Always output TWO versions:

### Chinese Reference (for understanding)
```
[镜头] ...
[面容] ...
[头冠] ...
[铠甲] ...
[兵器] ...
[坐骑/随从] ...
[场景] ...
[光影·六源] ...
[色彩] ...
[质感] ...
[参数] ...
```

### English Compact (copy-paste ready)
```
single paragraph, all layers compressed, under 1000 characters,
optimized for Midjourney / Nano Banana / Seedream
```

## Key Visual Corrections (Common AI Mistakes)

- 三尖两刃刀 ≠ trident: specify "slender spear-like, compact prongs, NOT trident"
- 铁鞭 ≠ whip: specify "rigid metal rod like judge's mace, NOT flexible NOT chain"
- 哮天犬 ≠ generic dog: specify "black sighthound, lean, steel-needle hackles"
- Always add negative prompts for common misreads

## Proven Deities Reference

| Deity | Key Visuals | Common AI Error | Fix |
|-------|------------|-----------------|-----|
| 杨戬 | Third eye, three-pointed lance, sighthound | Lance → trident | "spear-like, compact prongs" |
| 赵公明 | Black face, iron bian, black tiger | Bian → leather whip | "rigid rod, short mace, NOT flexible" |
