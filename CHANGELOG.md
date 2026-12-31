# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

- `create/` → `media/`：域目录改回 media（纯路径迁移，内容不变）

- `fiction/2026-11-17.md`：创作片段归位，自 context 迁入（经 quanttide-create 中转后纠正落点）

## [Unreleased]

### 变更

- 落位规矩由月份两层改为平铺：`<域>/YYYY-MM-DD.md`（如 `default/2026-10-06.md`），CONTRIBUTING.md 命名规则与 README.md 同步，与仓内现状一致

- `default/`、`devops/`、`family/` 的 `2026-12/` 月份目录改回平铺：11 篇日志移回各自域目录顶层，空月份目录删除，内容未改

### Removed

- `fiction/` 三篇日志（2026-10-31、11-01、11-17）迁至 quanttide-journal-of-fiction-production

- 9 篇隔天日志归位，自 context 迁入：default 集 11-22 至 12-02 共 7 篇、game 集 11-28、credit 集 11-28

### 迁出

- `game/` 分区（4 篇日志：2026-10-24、10-25、10-26、11-06）迁出至游戏研发领域仓日志子模块 `quanttide-journal-of-game-development`，按域/月重排——豫东战棋两篇入 `qtgame-war/`、研发反馈与奇迹暖暖构想两篇入 `default/`；源侧不留副本

### 新增

- `default/2026-10-29.md`、`agent/2026-10-29.md`、`code/2026-10-29.md`：三集 10-29 日志，自 `data/context` 由 `qtfounder asset maintain` 迁入；`agent/`、`code/` 为新增域目录
- 迁入 `data/context/{fiction,life,work}/journal/` 的 3 篇日志（2026-10-27）；fiction 按既有映射落 `write/`，其余按同名域分二级目录
- 迁入 `data/context/default/journal/` 的 2 篇日志（2026-10-27、2026-10-28），落 `default/2026-10/`；当天日志留在 context 随后迁
- `create/2026-10-28.md`：新领域目录，收创作与产品想法，自 context 的 `create/` 领域经 asset maintain 归位（原误作新资产，已纠正）
- 迁入 `data/context/{default,game,life,product,work}/journal/` 的 10 篇日志（2026-10-20 ~ 2026-10-26），按域与月份分二级目录；`game/`、`product/` 为新增域目录

### 变更

- `media/` 域目录更名为 `create/`：`media/2026-10/2026-10-16.md` → `create/2026-10/2026-10-16.md`（纯路径迁移，内容不变）

## [1.0.1] - 2026-10-24

### 新增

- 迁入 `data/context/{default,life,work,write}/journal/` 的 21 篇日志（2026-10-17 ~ 2026-10-23），按域与月份分二级目录；`life/` 为新增域目录
- 迁入 `data/context/{default,media,work,write}/journal/` 的 11 篇日志（2026-10-13 ~ 2026-10-16），按域与月份分二级目录；`media/` 为新增域目录
- 迁入 `data/context/think/journal/` 的 2 篇日志（2026-10-17 ~ 2026-10-18），按月份分二级目录 `think/<YYYY-MM>/`；`think/` 为新增域目录

## [1.0.0] - 2026-10-13

### 新增

- 仓库初始化：`README.md`、`CONTRIBUTING.md`（日志贡献指南）、`default/` 入口与 `CHANGELOG.md`
- 迁入 `data/archive/journal/default/` 的 183 篇日志（2026-03-11 ~ 2026-09-19），按月份分二级目录 `default/<YYYY-MM>/`
- 迁入 `data/context/default/journal/` 的 23 篇日志（2026-09-20 ~ 2026-10-12），按月份分二级目录 `default/<YYYY-MM>/`
- 迁入 `data/context/fiction/journal/` 的 21 篇创作日志（2026-09-05 ~ 2026-10-11），按月份分二级目录 `write/<YYYY-MM>/`
- 迁入 `data/archive/fiction/journal/` 的 4 篇创作日志（2026-03-16 ~ 2026-03-31），按月份分二级目录 `write/<YYYY-MM>/`
- 迁入 `data/context/work/journal/` 的 10 篇工作日志（2026-10-03 ~ 2026-10-12），按月份分二级目录 `work/<YYYY-MM>/`

### 变更

- 命名规则增加月份二级目录：`<域>/<YYYY-MM>/YYYY-MM-DD.md`
