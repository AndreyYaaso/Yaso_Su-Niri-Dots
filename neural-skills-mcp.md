# Скиллы и MCP

Снимок с машины, 27 декабря 2026. Общая библиотека: `~/.agents/skills`, 255 скиллов.

## Кто что видит

| Нейронка | Модель | Скиллы | MCP |
|---|---|---|---|
| Grok | `grok-4.7` | все 255 из `~/.agents/skills` и 22 своих в `~/.grok/bundled/skills` | встроенный `tasks`. В `~/.grok/config.toml` секции `[mcp_servers]` нет |
| OpenCode | локальная `huihui-qwen3-30b-a3b` через llama.cpp, `http://127.0.0.1:9931/v1` | своих нет | `notion` → `https://mcp.notion.com/mcp`, `firefox` → `npx -y @mozilla/firefox-mcp@latest` |
| Gemini / Antigravity | Gemini 4 Hydrogen | 5 общих ссылок и 21 встроенный скилл. Плагин `swarm` включён | `~/.gemini/config/mcp_config.json` пустой |
| Codex | `gpt-6.3-astra` | `~/.codex/skills` пустая | Notion есть только в кэше плагина, в `config.toml` не включён |

Файл модели: `~/Downloads/Huihui-Qwen3-30B-A3B-Instruct-2507-abliterated.Q4_K_S.gguf`.

Одни и те же 5 ссылок стоят в 57 домах агентов: `brainstorming`, `codebase-design`, `handoff`, `security-best-practices`, `security-threat-model`. Codex и OpenCode в этот набор не входят.

Отдельный проектный скилл: `cpp-3d-styles/skills/code-to-video-cpp`. Ссылка `.agents/skills/code-to-video-cpp` в том репозитории ещё не закоммичена.

## Свои скиллы Grok

- `build-with-ai`
- `code-review`
- `create-skill`
- `create-workflow`
- `design`
- `docx`
- `execute-plan`
- `game-assets`
- `imagine`
- `implement`
- `learn`
- `long-running-background-tasks`
- `pdf`
- `pptx`
- `pr-babysit`
- `resume-claude`
- `resume-codex`
- `resume-cursor`
- `review`
- `skill-design-principles`
- `statusline`
- `threejs-frame-conventions`

## Встроенные скиллы Antigravity

- `agy-customizations`
- `antigravity_guide`
- `automation`
- `conversations`
- `document_deliverables`
- `generative_ui`
- `mcp-app-development`
- `memory`
- `migrate-agent-settings`
- `migrate-workflows`
- `native_swarm`
- `native_swarm_coordination`
- `native_swarm_sizing`
- `permissioned-github`
- `plugin`
- `run-workflow`
- `swarm_monitor`
- `swarm_narrator`
- `swarm_pane`
- `theme`
- `ui-plugin-navigation`

## Библиотека `~/.agents/skills`

### Общие (27)

- `animated-infographic`
- `animation-principles`
- `brainstorming`
- `chart-animation`
- `codebase-design`
- `design-taste-frontend`
- `explainer-video`
- `find-skills`
- `frontend-design`
- `grill-me`
- `grilling`
- `handoff`
- `impeccable`
- `javascript-animation`
- `lower-thirds`
- `motion-art-direction`
- `multi-stage-dockerfile`
- `no-ai-design-slop`
- `no-ai-slop`
- `repo-launch-video`
- `security-best-practices`
- `security-threat-model`
- `setup-matt-pocock-skills`
- `talking-head-b-roll`
- `typescript-advanced-types`
- `vercel-react-best-practices`
- `webapp-testing`

### muapi (13)

- `muapi-ad-creative`
- `muapi-ai-clipping`
- `muapi-cinema-director`
- `muapi-instagram-post`
- `muapi-logo-creator`
- `muapi-nano-banana`
- `muapi-product-video-ad-maker`
- `muapi-seedance-2`
- `muapi-social-media-video`
- `muapi-ugc-video-factory`
- `muapi-ui-design`
- `muapi-youtube-shorts`
- `muapi-youtube-thumbnail`

### remotion (15)

- `remotion-best-practices`
- `remotion-captions`
- `remotion-create`
- `remotion-docs`
- `remotion-elements`
- `remotion-interactivity`
- `remotion-license`
- `remotion-maps`
- `remotion-markup`
- `remotion-multimedia`
- `remotion-render`
- `remotion-saas`
- `remotion-studio`
- `remotion-upgrade`
- `remotion-video`

### scenario, картинки и видео (86)

- `scenario`
- `scenario-3d`
- `scenario-3d-worlds`
- `scenario-ace-step`
- `scenario-ad-variants`
- `scenario-admin-analytics`
- `scenario-asset-analysis`
- `scenario-audio`
- `scenario-brand-kit`
- `scenario-caption-studio`
- `scenario-chatgpt-pet-create`
- `scenario-chatgpt-pet-update`
- `scenario-comic-creator`
- `scenario-consistency`
- `scenario-delete-restore`
- `scenario-elevenlabs`
- `scenario-fan-cam`
- `scenario-formats`
- `scenario-game-assets`
- `scenario-game-ua-ads`
- `scenario-gemini-image`
- `scenario-gemini-omni`
- `scenario-gpt-image`
- `scenario-grok-imagine-image`
- `scenario-grok-imagine-video`
- `scenario-happywan-films`
- `scenario-identity-library`
- `scenario-ideogram`
- `scenario-image`
- `scenario-image-editing`
- `scenario-inspiration`
- `scenario-kinetic-film`
- `scenario-kinetic-music-video`
- `scenario-kling`
- `scenario-luma-image`
- `scenario-luma-video`
- `scenario-mai-image`
- `scenario-mangaka`
- `scenario-meshy`
- `scenario-minimax-music`
- `scenario-minimax-video`
- `scenario-model-comparison`
- `scenario-model-training`
- `scenario-moderation`
- `scenario-motion-loops`
- `scenario-multi-reference`
- `scenario-orbit-views`
- `scenario-patina-retexture`
- `scenario-playable-ads`
- `scenario-product-shots`
- `scenario-quality-gate`
- `scenario-reel-recast`
- `scenario-refine-loop`
- `scenario-report`
- `scenario-reve`
- `scenario-rodin`
- `scenario-runway`
- `scenario-seedance`
- `scenario-seedance-drafts`
- `scenario-seedance-music-video`
- `scenario-seedance-storyboard`
- `scenario-seedream`
- `scenario-side-view-game-kit`
- `scenario-skyboxes`
- `scenario-sonilo`
- `scenario-sparc3d`
- `scenario-sprite-animation`
- `scenario-storyboards`
- `scenario-task-tracking`
- `scenario-team-admin`
- `scenario-text-overlay`
- `scenario-textures`
- `scenario-thumbnails`
- `scenario-ugc`
- `scenario-veo`
- `scenario-video`
- `scenario-video-ads`
- `scenario-video-assembly`
- `scenario-video-color-grade`
- `scenario-video-editing`
- `scenario-video-to-motion`
- `scenario-vidu`
- `scenario-walkable-room`
- `scenario-wan`
- `scenario-workflow-authoring`
- `scenario-workflows`

### scenario, 3ds Max (12)

- `scenario-3dsmax-animation-rigging`
- `scenario-3dsmax-archviz`
- `scenario-3dsmax-expert`
- `scenario-3dsmax-fx`
- `scenario-3dsmax-game-assets`
- `scenario-3dsmax-generation`
- `scenario-3dsmax-lighting-rendering`
- `scenario-3dsmax-materials`
- `scenario-3dsmax-modeling`
- `scenario-3dsmax-scene`
- `scenario-3dsmax-scripting`
- `scenario-3dsmax-uv-baking`

### scenario, After Effects (14)

- `scenario-after-effects-3d`
- `scenario-after-effects-animation`
- `scenario-after-effects-character-rigging`
- `scenario-after-effects-color-delivery`
- `scenario-after-effects-compositing`
- `scenario-after-effects-expert`
- `scenario-after-effects-expressions`
- `scenario-after-effects-motion-production`
- `scenario-after-effects-project`
- `scenario-after-effects-scripting`
- `scenario-after-effects-shape-layers`
- `scenario-after-effects-tracking`
- `scenario-after-effects-typography`
- `scenario-after-effects-vfx`

### scenario, Blender (16)

- `scenario-blender-2d-animation`
- `scenario-blender-animation`
- `scenario-blender-blockout`
- `scenario-blender-expert`
- `scenario-blender-export`
- `scenario-blender-geometry-nodes`
- `scenario-blender-grease-pencil`
- `scenario-blender-hair`
- `scenario-blender-hard-surface`
- `scenario-blender-lighting-rendering`
- `scenario-blender-previs-storyboard`
- `scenario-blender-retopology`
- `scenario-blender-rigging`
- `scenario-blender-sculpting`
- `scenario-blender-texturing-shading`
- `scenario-blender-uv-baking`

### scenario, Godot (14)

- `scenario-godot-2d`
- `scenario-godot-3d-world`
- `scenario-godot-animation`
- `scenario-godot-architecture`
- `scenario-godot-audio`
- `scenario-godot-expert`
- `scenario-godot-gameplay`
- `scenario-godot-multiplayer`
- `scenario-godot-performance-export`
- `scenario-godot-pipeline-automation`
- `scenario-godot-rendering-lighting`
- `scenario-godot-shaders`
- `scenario-godot-ui`
- `scenario-godot-vfx`

### scenario, Maya (11)

- `scenario-maya-animation`
- `scenario-maya-deformation`
- `scenario-maya-expert`
- `scenario-maya-fx`
- `scenario-maya-groom`
- `scenario-maya-lighting-rendering`
- `scenario-maya-lookdev`
- `scenario-maya-modeling`
- `scenario-maya-pipeline-scripting`
- `scenario-maya-retopology-uv`
- `scenario-maya-rigging`

### scenario, Roblox (14)

- `scenario-roblox-animation`
- `scenario-roblox-architecture`
- `scenario-roblox-assets`
- `scenario-roblox-data`
- `scenario-roblox-environment`
- `scenario-roblox-expert`
- `scenario-roblox-gameplay`
- `scenario-roblox-luau`
- `scenario-roblox-monetization`
- `scenario-roblox-networking`
- `scenario-roblox-performance`
- `scenario-roblox-tooling`
- `scenario-roblox-ui`
- `scenario-roblox-vfx-audio`

### scenario, Unity (14)

- `scenario-unity-2d`
- `scenario-unity-animation`
- `scenario-unity-architecture`
- `scenario-unity-expert`
- `scenario-unity-gameplay`
- `scenario-unity-mobile`
- `scenario-unity-performance`
- `scenario-unity-pipeline-automation`
- `scenario-unity-rendering-lighting`
- `scenario-unity-shaders`
- `scenario-unity-ui`
- `scenario-unity-vfx`
- `scenario-unity-web`
- `scenario-unity-world-building`

### scenario, Unreal (10)

- `scenario-unreal-animation`
- `scenario-unreal-cinematics`
- `scenario-unreal-expert`
- `scenario-unreal-gameplay`
- `scenario-unreal-lighting-rendering`
- `scenario-unreal-materials`
- `scenario-unreal-performance`
- `scenario-unreal-pipeline-automation`
- `scenario-unreal-vfx`
- `scenario-unreal-world-building`

### scenario, ZBrush (9)

- `scenario-zbrush-automation`
- `scenario-zbrush-character-creature`
- `scenario-zbrush-expert`
- `scenario-zbrush-hard-surface`
- `scenario-zbrush-paint-render`
- `scenario-zbrush-pose-print`
- `scenario-zbrush-retopology-export`
- `scenario-zbrush-sculpting`
- `scenario-zbrush-stylized`
