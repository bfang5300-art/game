# 酷跑正式游戏工程

`game/` 是正式游戏的独立目录，后续地图、角色、道具、敌人、伤害、关卡等内容都应优先在这里扩展。

本目录不依赖外层 demo 的 `index.html`、`script.js`、`styles.css` 作为运行入口；外层同级的 `resource/` 作为正式游戏素材库和历史 demo 素材库共存，运行时当前只读取本目录内资源。当前地图资源已经复制到 `game/assets/map/`。

## 目录结构

```text
game/
  assets/
    map/
      bg/
      terrain_runway/
      terrain_cliff/
      terrain_island/
      terrain_placeholder/
      terrain_seam/
  docs/
  src/
    core/
      GameApp.js
    map/
      mapConfig.js
      mapGenerator.js
      mapRenderer.js
    shared/
      random.js
    styles/
      game.css
    main.js
  index.html
  package.json
```

同级资源库：

```text
resource/
  bg/
  terrain_cliff/
  terrain_island/
  terrain_placeholder/
  terrain_runway/
  terrain_seam/
  item/
    static/
      item_pickups/
      traps/
      treasure_chest/
    animated/
      props_destructible/
  traps/
  treasure/
  props/
  ui/
  vfx/
```

## 当前地图能力

- 使用 `segmentCount` 控制地图规模，不使用固定像素长度。
- 使用 seed 生成可复现地图。
- 支持 `runway`、`cliff`、`island`、`cliff + island combo`。
- runway 使用 `01-06` 映射规则。
- `06` 只在中间块且左右层级都比自己低时出现。
- runway 和 cliff 共用三层地块裁切规则。
- 三层 `05` 使用底部 20% 拉伸 50px 的特殊处理。
- island 单图缩放，不使用 runway/cliff 的层级裁切规则。
- island 会做左右上下邻层避让。
- placeholder/seam 当前只复制资源，不参与随机生成。

## 新增玩法文档

- [正式闯关玩法需求文档](./docs/items-traps-treasure-requirements.md)
- [正式游戏接入与规则需求文档](./docs/rules-integration-requirements.md)
- [正式游戏资源提示词文档](./docs/resource-prompt-sheet.md)
- [正式程序落地需求文档](./docs/program-implementation-requirements.md)
- [正式闯关主题包与资源包需求文档](./docs/map-theme-pack-requirements.md)
- 文档已明确要求保留现有游戏风格，并将道具、陷阱、宝箱、特效、可破坏物作为独立系统规划。
- `resource/item/` 建议按 `static/` 和 `animated/` 分开整理，`static/` 下再按 `item_pickups/`、`traps/`、`treasure_chest/` 分组，`animated/` 下放帧动画类可破坏物。
- `resource/item/animated/props_destructible/` 当前按木箱、木桶、石堆三类四帧动画整理，正式资源默认展示第 1 帧。

## 模块边界

- `src/map/mapConfig.js`：所有地图资源、模板、渲染参数和规则配置。
- `src/map/mapGenerator.js`：根据 seed 和段数生成地图数据。
- `src/map/mapRenderer.js`：只负责把地图数据渲染成 DOM。
- `src/core/GameApp.js`：当前负责启动地图和横向拖拽浏览，后续可接玩家控制、相机、暂停等系统。

## 运行

```bash
cd game
python3 -m http.server 8138
```

然后访问：

```text
http://127.0.0.1:8138/
```
