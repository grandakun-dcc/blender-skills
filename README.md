# Blender Agent Skills

Blender 5.2 / 5.3 的专业工作流技能集，fork 自 [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)（MIT 协议）。本仓库只保留技能本体，供 Codex、Claude Code 等 Agent 直接安装加载，去掉了上游的文档、示例、测试与安装器等源码内容。

## 技能列表

| 调用名 | 用途 | 分类 |
| --- | --- | --- |
| blender-core | bpy 运行、.blend 检查、API 纠错与整体规划 | core |
| blender-hardsurface-modeling | 硬表面建模 | modeling |
| blender-retopology-uv | 重拓扑、UV 与贴图密度 | modeling |
| blender-sculpting | 雕刻与高模细节 | modeling |
| blender-addon-development | 插件 / 扩展开发与调试 | development |
| blender-animation | 关键帧、动作槽、NLA 与重定向 | animation |
| blender-character-rigging | 骨骼、Rigify 与蒙皮 | rigging |
| blender-facial-shapekeys | 表情 shape keys 与面部绑定 | rigging |
| blender-clothing | 服装随动与权重转移 | rigging |
| blender-camera-framing | 相机取景与镜头检查 | camera |
| blender-lighting-lookdev | 灯光、HDRI 与转盘展示 | lookdev |
| blender-rendering | Cycles / EEVEE 渲染 | rendering |
| blender-compositing | 合成与调色 | rendering |
| blender-pbr-materials | PBR 材质与贴图 | materials |
| blender-texture-baking | 法线 / AO / PBR 烘焙 | materials |
| blender-hair-grooming | 毛发与游戏发片 | grooming |
| blender-geometry-nodes | 几何节点与程序化建模 | procedural |
| blender-simulation | 布料、刚体、流体与烟雾模拟 | simulation |
| blender-weather-fx | 天空、天气与体积雾 | environment |
| blender-environment-kits | 地形、散布与场景套件 | environment |
| blender-scene-setup | 单位、命名、集合与库管理 | scene |
| blender-game-optimization | 游戏资产减面与 LOD | optimization |
| blender-export-pipelines | Unity / Unreal / Roblox / Godot 导出 | pipeline |
| blender-pipeline-automation | 批处理与 CI 自动化 | pipeline |
| blender-gaussian-splats | 高斯泼溅导入与检查 | pipeline |
| blender-stylized-npr | 卡通 / NPR 风格化 | lookdev |
| blender-video-editing | VSE 剪辑与跟踪 | post |
| blender-asset-qa | 资产交付前复核 | validation |

## 安装

用 Codex 内置的 skill-installer，从版本 tag 安装到本机技能目录。本机 Codex 读取的是 `~/.agents/skills`，所以 `--dest` 指向那里：

```powershell
$tag = 'v2.1.2-dcc'
$installer = "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py"
$dest = "$env:USERPROFILE\.agents\skills"

python $installer --repo grandakun-dcc/blender-skills --ref $tag --dest $dest --path `
  skills/blender-addon-development `
  skills/blender-animation `
  skills/blender-asset-qa `
  skills/blender-camera-framing `
  skills/blender-character-rigging `
  skills/blender-clothing `
  skills/blender-compositing `
  skills/blender-core `
  skills/blender-environment-kits `
  skills/blender-export-pipelines `
  skills/blender-facial-shapekeys `
  skills/blender-game-optimization `
  skills/blender-gaussian-splats `
  skills/blender-geometry-nodes `
  skills/blender-hair-grooming `
  skills/blender-hardsurface-modeling `
  skills/blender-lighting-lookdev `
  skills/blender-pbr-materials `
  skills/blender-pipeline-automation `
  skills/blender-rendering `
  skills/blender-retopology-uv `
  skills/blender-scene-setup `
  skills/blender-sculpting `
  skills/blender-simulation `
  skills/blender-stylized-npr `
  skills/blender-texture-baking `
  skills/blender-video-editing `
  skills/blender-weather-fx
```

安装完成后重启 Codex 或新开对话让技能生效。安装器不会覆盖已存在的同名技能目录，重装前请先备份或删除旧目录。

## 版本与上游

- 本仓库对应上游 release `v2.1.2`（插件版本 2.1.2），以 tag `v2.1.2-dcc` 固定技能集合。
- 上游仓库：https://github.com/EL4CTEO/blender-skills （MIT License）。
