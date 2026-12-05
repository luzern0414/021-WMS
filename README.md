# 仓储管理系统（WMS）

现有资料覆盖仓储业务与粮油调度。工作区收录六个参考源码仓库。

## 本地启动

各参考仓库在自己的 README 中维护安装和启动方式。项目自身的启动、验证和环境配置入口随应用实现登记。

## 目录说明

| 目录 | 内容 |
| --- | --- |
| [src/](src/) | 产品代码按实际端或模块放置 |
| [src/reference/frontend/](src/reference/frontend/) | GreaterWMS、GreaterWMS App、ModernWMS、MT-WMS、OpenWMS UI |
| [src/reference/backend/](src/reference/backend/) | OpenWMS 后端 |
| [docs/01-原始资料/](docs/01-原始资料/) | [仓储需求](docs/01-原始资料/01-仓储需求.docx)与[粮油 AI 调度方案](docs/01-原始资料/02-粮油AI调度方案0805.pptx) |
| [docs/02-对接资料/](docs/02-对接资料/) | 双方确认的方案、清单和交付材料 |
| [docs/03-开发资料/](docs/03-开发资料/) | 功能、技术、测试及运维资料 |
| [config/](config/) | 项目配置 |
| [infra/migrations/](infra/migrations/) | 数据库迁移，见[迁移说明](infra/README.md) |
| [log/](log/) | 本地运行日志 |

`frontend-sources/` 提供已有演示的路径。OpenWMS UI 正从此处运行，标准源码目录通过 Windows 目录链接指向原目录。其余前端仓库的旧路径链接到新位置，DemoKit 继续用原路径读取 ModernWMS 的固定版本。

目录整理记录和历史调研位于 `E:\Skill输出\Luz-Project\005-021-WMS目录规范`。

## Git 协作

参考源码各自维护 Git 历史。在各自仓库根目录查看分支和本地改动。工作区的[忽略清单](.gitignore)排除了参考源码、兼容入口、原始资料、运行日志及环境实值。

## 配置

非秘密配置放在 `config/`。参考 [.env.example](.env.example) 登记实际采用的环境变量，实值由本地环境或部署环境注入。
