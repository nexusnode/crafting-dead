<h1 align="center">
  <a href="https://craftingdead.com/"><img src="./image/crafting-dead.jpg" width="100%" alt="Crafting Dead · Minecraft Java Edition"></a>
</h1>

<p align="center">
  <a href="https://craftingdead.com/play"><picture><source media="(max-width: 600px)" srcset="./image/play-small-zh.png"><img src="./image/play-zh.png" width="32%" alt="开始游戏"></picture></a>
  <a href="https://craftingdead.com/wiki"><picture><source media="(max-width: 600px)" srcset="./image/guide-small-zh.png"><img src="./image/guide-zh.png" width="32%" alt="生存指南"></picture></a>
  <a href="https://discord.gg/HJrKREwJym"><picture><source media="(max-width: 600px)" srcset="./image/discord-small.png"><img src="./image/discord-zh.png" width="32%" alt="加入 Discord"></picture></a>
</p>

<p align="center">
  <a href="https://craftingdead.com/news">动态</a> ·
  <a href="https://craftingdead.com/forums">论坛</a> ·
  <a href="https://craftingdead.com/status">状态</a> ·
  <a href="./README.md" lang="en">English</a>
</p>

**Crafting Dead（行尸走肉）** 是一款适用于 Minecraft Java 版的丧尸生存模组。小镇里的一声枪响，可能救下队友，也可能暴露你们的位置。搜集食物，改装步枪，别忘了在快捷栏里留一卷绷带。

## 安装整合包

1. 前往 [CurseForge 上的 Crafting Dead 官方整合包页面](https://www.curseforge.com/minecraft/modpacks/crafting-dead-modpack)，选择 **Install**。
2. 使用 Minecraft Java 版账号登录，在 CurseForge 客户端启动新建的游戏配置。
3. 如果要联机，请先确认整合包版本与服务器一致。

遇到安装问题或收到测试邀请，请查看[安装与测试指南](https://craftingdead.com/play)。想找人一起玩？可以去论坛[寻找队友](https://craftingdead.com/forums/find-a-team)。

<a href="https://craftingdead.com/wiki"><img src="./image/field-kit.jpg" width="100%" alt="俯瞰山谷的瞭望塔、工作台上的步枪和装有急救用品的物资箱"></a>

## 野外生存

- **[规划路线](https://craftingdead.com/wiki/start)** · 进镇前先备好饮用水，选一处醒目的地标，方便走散后集合。
- **[改装武器](https://craftingdead.com/wiki/guns)** · 确认弹匣与步枪匹配，再到枪械工作台比较配件。
- **[处理伤口](https://craftingdead.com/wiki/medical)** · 用干净的布条止血。如果需要使用急救包，记得让队友守住门口。

在[物品与合成配方索引](https://craftingdead.com/wiki/items)里可以查到合成材料和武器参数。维基包含 Alpha 测试版的内容，部分细节可能与所用的整合包版本不同。

## 阅读源码

`1.18.x` 分支对应 **Minecraft 1.18.2** 和 **Forge 40.3.0**，请使用 **JDK 17** 与仓库自带的 Gradle Wrapper。

| 模块 | 主要内容 |
| --- | --- |
| [Core](../crafting-dead-core) | 枪械、配件、装备与战斗系统 |
| [Survival](../crafting-dead-survival) | 丧尸变种、战利品与生存机制 |
| [Decoration](../crafting-dead-decoration) | 家具、装饰物和建筑方块 |
| [WorldGuard](../crafting-dead-worldguard) | 控制射击、感染、口渴等机制的区域规则 |

[构建与贡献指南](./CONTRIBUTING.md) · [构建记录](https://github.com/nexusnode/crafting-dead/actions/workflows/crafting-dead.yml) · [GitHub 讨论区](https://github.com/nexusnode/crafting-dead/discussions)

## 寻求帮助与反馈问题

- **安装与玩法** · 在[帮助与支持版块](https://craftingdead.com/forums/help)提问。
- **程序错误** · 提交前请先[搜索已有问题](https://github.com/nexusnode/crafting-dead/issues)，并注明整合包版本、复现步骤和实际结果。
- **账号问题** · 请通过[私密反馈表单](https://craftingdead.com/bugs)提交。请勿提供密码、绑定码或恢复密钥。

---

Crafting Dead 始于 Minecraft 1.5，最初以 F3RULLO 的枪械模组为基础。感谢 **NEXUSNODE**、**CakeBrains**、**Sm0keySa1m0n**、**Arzio**、**F3RULLO14**、**Hallzmine** 以及[所有贡献者](https://github.com/nexusnode/crafting-dead/graphs/contributors)。

使用条款请参阅 [NEXUSNODE 许可协议](../LICENSE.txt)。发布视频或直播时，请在简介里附上[官方整合包链接](https://www.curseforge.com/minecraft/modpacks/crafting-dead-modpack)。如需咨询商业用途或授权，请[联系 NEXUSNODE](mailto:brad@nexusnode.com)。

<a href="https://www.yourkit.com/"><img src="https://www.yourkit.com/images/yklogo.png" width="88" alt="YourKit"></a>

感谢 YourKit 通过 [Java Profiler](https://www.yourkit.com/java/profiler/)、[.NET Profiler](https://www.yourkit.com/dotnet-profiler/features/) 和 [YouMonitor](https://www.yourkit.com/youmonitor/download/) 为本项目提供支持。
