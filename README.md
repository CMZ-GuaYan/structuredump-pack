# 探险者指南针结构汉化

给探险者指南针（Explorer's Compass）用的结构名中文对照资源包，显示格式固定为：

`[模组名]结构中文名(英文结构名)`

## 内容

- 覆盖整合包运行时实际注册的结构，逐条对照生成，不依赖人工整理的清单
- 优先采用各模组自带的官方中文译名，官方没有的按 `[模组]中文(英文)` 的命名逻辑补全
- 按命名空间（mod id）分段，段内按结构英文名排序，段落标题就是模组中文名
- 纯客户端资源包，不修改任何模组文件，可随时启用或停用

## 安装

1. 打开索引文件取最新包： <https://cmz-guayan.github.io/structuredump-pack/index.json> ，其中 `download` 字段就是当前包的直链
2. 把 zip 放进 `versions/<整合包>/resourcepacks/`，在游戏内启用；或者交给 Paxi 放在 `config/paxi/resourcepacks/`
3. 探险者指南针的配置保持 `translateStructureNames = true`

## 更新方式

本页不固定版本号，最新的包名、大小、sha1 和更新时间都以 `index.json` 为准。整合包结构有增减时，重新导出并覆盖上传同名索引条目即可，安装地址不变。

## 配套 mod：StructureDump

Forge 1.20.1 下的一个小工具，进世界后把当前整合包的结构注册表导出到 `config/structure_dump/`：

- `structures.csv`：结构键、命名空间、路径、模组 ID、英文兜底名
- `lang_en_us.json` / `lang_zh_cn.json`：可直接用于生成资源包的语言文件
- 一键可用的资源包 zip

换整合包时用它重新导出结构清单，再按同样的命名规则生成语言文件，就能产出新的汉化包。