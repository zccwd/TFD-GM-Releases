# TFD GM · 最新最潮的修改器

[下载最新版 / Download the latest release](https://github.com/zccwd/TFD-GM-Releases/releases/latest) · Windows x64 · TFD Offline 0.7.3 · Build 786341

仅用于已有的离线版。免费社区工具，发布包不含游戏、账号或存档。**修改前请备份存档。**  
Free community tool for an existing offline installation. No game, account or save is included. **Back up your saves before editing.**

## 下载与安装 / Download and installation

| 文件 / File | 简体中文 | English |
|---|---|---|
| **Setup** | 安装版。退出游戏、启动器和 GM，选择含 `启动器.cmd` 的目录，点击安装 / 更新。可从 `GM\GM.cmd` 打开面板。 | Close the game, launcher and GM. Select the folder containing `启动器.cmd`, install or update, then run `GM\GM.cmd` to open the panel. |
| **Desktop** | 外置版可独立编辑存档，已自带运行组件，无需另下 Setup。 | Desktop supports standalone save editing and includes the GM runtime. No separate Setup download is needed. |
| **.sha256** | 可选校验文件。用 PowerShell 的 `Get-FileHash` 计算 EXE 的 SHA-256，与同名校验文件比较。 | Optional checksum. Use PowerShell’s `Get-FileHash` on the EXE and compare the SHA-256 digest with the matching file. |

**R32修复版 / R32 hotfix** · [安装版 / Setup](https://github.com/zccwd/TFD-GM-Releases/releases/download/r32/TFD-GM-Setup-0.7.3-R32.exe) · [外置版 / Desktop](https://github.com/zccwd/TFD-GM-Releases/releases/download/r32/TFD-GM-Desktop-0.7.3-R32.exe)

### 外置版启用游戏规则 / Enable in-game rules in Desktop

原 R32 用户请重新下载。退出游戏、启动器和 GM 面板，在新版外置程序中选择含 `启动器.cmd` 的目录，点击 **一键安装 / 更新组件**。确认组件已连接后重启游戏。保存武器或继承者模块词条后，在离线单人模式切换地图查看效果。

If you have the original R32, download it again. Close the game, launcher and GM panel. In Desktop, select the folder containing `启动器.cmd` and click **一键安装 / 更新组件** (Install / Update Components). Verify the connection and restart the game. After saving weapon or Descendant module stats, change maps in offline solo mode to check the result.

## 一键卸载与旧版兼容 / Uninstall and legacy support

**两个版本均可卸载 GM，旧版无需先升级。**  
**Both packages can remove GM, including older installations without a prior upgrade.**

1. 完全退出游戏、启动器和 GM，打开修复版 Setup 或 Desktop。  
   Close the game, launcher and GM, then open the R32 hotfix version of Setup or Desktop.
2. 选择含 `启动器.cmd` 的离线启动器目录，点击 **一键卸载 GM** 并确认路径。  
   Select the folder containing `启动器.cmd`, click **一键卸载 GM** (Uninstall GM) and confirm the path.
3. 安装程序从包内恢复并校验 23 个原版文件，移除 4 个 GM 脚本，将整个 GM 目录及配置移到 `backups`。无需旧安装备份。  
   Setup restores and verifies 23 original files, removes four GM scripts and moves the GM directory and its preferences to `backups`. No earlier installation backup is required.

**账号、存档及已写入的修改会保留。**「还原上次安装」只回退一次安装。独立下载的 Desktop EXE 不受影响。  
**Accounts, saves and edits already written to saves are preserved.** Restore Last Installation rolls back one installation. The standalone Desktop EXE is unaffected.

已验证 R21、R30、R31 直接卸载。其余旧版按文件校验值识别，未知后端改动会阻止卸载，以免覆盖其他补丁。仅适用于 0.7.3 / 786341。  
Direct removal was tested with R21, R30 and R31. Other legacy builds are recognized by checksum. Unknown backend changes stop removal to protect other patches. Only for 0.7.3 / 786341.

## 功能指南 / Feature guide

| 功能 / Feature | 简体中文 | English |
|---|---|---|
| 存档与账号 / Saves | 自动识别当前存档，或手动选择 `characters.sqlite3`。写入前核对账号和角色，支持查看记录、比较备份和恢复快照。 | Detect the active save or select `characters.sqlite3` manually. Check the account and character before writing. Review changes, compare backups and restore snapshots. |
| 单角色与货币 / Characters and currency | 在「单角色修改」选择目标继承者。货币页集中编辑余额、检测未知货币，确认暂存改动后再写入。 | Select a Descendant for individual edits. Use Currency to edit balances, detect unrecognized currencies and review pending changes before saving. |
| 物品与配装 / Items and builds | 搜索物品和装备，查看图鉴与图片。用配装工具预览搭配、检查变更并应用。 | Search items and equipment, browse illustrated entries, preview builds and review changes before applying them. |
| 装备与词条 / Gear and affixes | 在词条编辑里选择武器、反应堆或外部组件，调整装备等级和词条数值。原词条倍率支持 **×2、×3、×5、×10、×20**，按原值计算，预览后保存。 | Select a weapon, reactor or external component to edit its level and affixes. Scale supported values by **×2, ×3, ×5, ×10 or ×20** from their original values, then review and save. |
| 继承者模块 / Descendant modules | 修改模块词条数值和容量消耗，支持恢复原值。触发器模块在继承者模块下单独分类。 | Edit stat values and capacity costs or restore original values. Trigger modules have a separate category under Descendant Modules. |
| 武器模块 / Weapon modules | 从左侧按图片选择已装备武器，查看当前配置的模块，也可切换至全部武器模块。 | Select an equipped weapon by its image to inspect its current modules, or switch to the full weapon module list. |
| 怪物加强 / Enemies | 独立调整生命、护盾、攻击、防御和属性抗性，面板范围各 **1–1000 倍**。刷怪数量 **1–100 倍**。先用低倍率测试，新刷出的敌人更便于对比。 | Set HP, shields, attack, defense and elemental resistance independently from **1× to 1,000×**. Spawn count ranges from **1× to 100×**. Start low and compare newly spawned enemies. |
| 载具与移动 / Vehicles and movement | 「载具调整」分别控制车速和加速度。「移动与拾取」控制角色跑速、疾跑、刹车和拾取范围。速度加成 +100% 表示目标为原值的两倍。 | Vehicle settings separate speed and acceleration. Movement and Pickup controls running, sprinting, braking and pickup range. A +100% speed bonus targets twice the base value. |
| 抓钩与伙伴 / Grappling and Fellows | 调整抓钩充能、冷却、次数、射程和飞行速度。设置伙伴搜寻、收取范围与补给、自动分解间隔。 | Tune grapple recharge, cooldown, charges, range and travel speed. Set Fellow search and pickup radii, supply intervals and automatic dismantling intervals. |
| 掉落与奖励 / Loot and rewards | 分别设置任务结算、挑战、每日和成就奖励，调整掉落、追踪保底、宝箱和无定形材料的奖励权重。 | Configure mission, challenge, daily and achievement rewards. Adjust drops, tracked reward progress, chest odds and Amorphous Material reward weights. |
| 成长与研究 / Progression and research | 调整精通与本原经验、背包和仓库容量、研究时间与槽位、金币和材料消耗及成品数量。 | Tune Mastery and Arche XP, inventory and storage capacity, research time and slots, crafting costs and output quantities. |
| 强化与洗练 / Enhancement | 设置装备生成词条保底、偏好或避开词条，调整洗练与强化费用、强化核和先觉卡相关规则。 | Set minimum affix rolls, favor or avoid specific options and adjust reroll costs, enhancement costs, cores and Ancestor Module rules. |
| 分解与收藏 / Dismantling | 调整分解收益和自动收藏条件。野外自动分解仅针对符合条件的新拾取装备。手动分解垃圾时，背包与储物箱分别处理，穿戴、预设和收藏保护仍生效。 | Set dismantling returns and auto-favorite criteria. Field auto-dismantling applies only to eligible new pickups. Junk is processed separately in inventory and storage. Equipped, preset and favorited items remain protected. |

## 使用提示 / Tips

- **查找功能 / Find a tool**　面板中按 `Ctrl+K` 搜索功能。按 `F5` 重读存档前先保存暂存的货币修改。  
  Press `Ctrl+K` to search tools. Save pending currency edits before using `F5` to reload the save.
- **生效时间 / When changes apply**　安装后完整重启游戏。部分规则保存即生效，怪物与模块改动建议切换地图后验证。直接修改存档前先退出游戏，避免进度被覆盖。  
  Restart the game after installation. Some rules refresh on save. Change maps before checking enemy or module edits. Exit the game before direct save edits to avoid conflicting writes.
- **还原 / Recovery**　安装程序的还原按钮撤销最近一次安装。恢复角色进度请使用存档快照。分解前请检查标记和所在仓库。  
  Setup can roll back the last installation. Use a save snapshot to restore character progress. Check tags and storage location before dismantling.

## Credits / 致谢

[TFD-offline](https://github.com/Auth3r/TFD-offline) · 原始代码作者 呵 · 项目维护者 狗屁王 · 项目贡献者 星⭐空、~。

Free distribution only. No unauthorized resale or paid bundling. 非官方社区工具，禁止未经授权的商业转售、收费分发和捆绑收费。
