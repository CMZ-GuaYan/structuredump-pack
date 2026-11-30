# 探险者指南针结构汉化（合并版）

显示格式：`[模组名]结构中文名(英文结构名)`

## 当前版本 v1.6
- 键数：2587（结构键 2555，覆盖运行时全部 718 个结构 ID）
- 文件：explorerscompass-zh_cn-v1.6.zip（55257 B，sha1 2c1168f5…）
- 适配：Minecraft 1.20.1 / pack_format 15
- v1.6 变更：208 条改用模组自带官方译名；补入 17 个官方有而包里缺的键；全量统一为 `[模组]中文(英文)` 格式（内层括号改全角）；去重

## 安装
1. 下载 zip，放进 `versions/<整合包>/config/paxi/resourcepacks/`（Paxi 自动加载）
   或 `versions/<整合包>/resourcepacks/` 后手动启用
2. 探险者指南针配置需保持 `translateStructureNames = true`

## 更新索引
- 索引：https://cmz-guayan.github.io/structuredump-pack/index.json
- 直链：https://cmz-guayan.github.io/structuredump-pack/explorerscompass-zh_cn-v1.6.zip

## 配套 mod
StructureDump（Forge 1.20.1）：进世界后导出 `config/structure_dump/`（structures.csv、lang_en_us.json、lang_zh_cn.json、一键资源包 zip），用于换整合包时重新提取结构并生成 lang。