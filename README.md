<p align="center"><img src="assets/covers/13-wilderness-survival.jpg" alt="荒野生存 项目封面" width="100%"></p>

<h1 align="center">荒野生存 · Wilderness Survival</h1>

<p align="center">双版本游戏：v1 经典 2D 稳定版，v3 拟真 3D 开发版</p>

<p align="center">
  <a href="https://aiyangdie.github.io/wilderness-survival/">版本入口</a> ·
  <a href="https://aiyangdie.github.io/wilderness-survival/v1-2d/">玩 v1</a> ·
  <a href="https://aiyangdie.github.io/wilderness-survival/v3-3d/">玩 v3</a>
</p>

## 简介

同一仓库里并行的两个版本：v1 是冻结维护的 2D 经典版，玩法完整、可下载离线玩；v3 是活跃开发的第三人称 3D 版，角色与动作更拟真。首页只做版本选择。

## 版本对比

| 版本 | 状态 | 说明 |
|---|---|---|
| v1.0 2D 经典版 | 稳定，冻结维护 | 支持下载离线游玩 |
| v3.0 3D 拟真版 | 活跃开发 | 第三人称 3D，拟真人体与行走动画 |

## 下载 v1 离线版

- 最新：https://github.com/aiyangdie/wilderness-survival/releases/latest/download/wilderness-survival-v1-2d.zip
- 全部版本：[Releases](https://github.com/aiyangdie/wilderness-survival/releases)

解压后打开文件夹里的 `index.html` 即可游玩，不需要联网。

## 操作

**v1 2D**

| 按键 | 功能 |
|---|---|
| WASD | 移动 |
| Shift | 冲刺 |
| 左键 | 攻击 |
| E | 交互 / 采集 / 食用 |
| C / B / Tab | 合成 / 建造 / 背包 |

**v3 3D**

| 按键 | 功能 |
|---|---|
| WASD | 移动 |
| Shift | 奔跑 |
| 鼠标 | 视角（需锁定指针） |
| 左键 | 攻击 |
| E | 采集 / 食用 |
| 空格 | 跳跃 |

推荐 Chrome / Edge，并允许鼠标指针锁定。

## 项目结构

```
index.html     版本选择首页
v1-2d/         2D 经典版（冻结维护）
v3-3d/         3D 拟真版（活跃开发）
  js/game.js   主循环
  js/human.js  拟真人体与行走动画
  js/world.js  世界生成
```

## 发版

推送 `v1.x.x` 标签会自动打包 `v1-2d/` 并上传 Releases：

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 许可证

仓库未附 LICENSE 文件，README 原有声明为 MIT，商用或分发前请与作者确认。
