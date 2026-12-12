# Death List

![Minecraft Java](https://img.shields.io/badge/Minecraft%20Java-1.21%20%E2%80%93%2026.3-green)
![Environment](https://img.shields.io/badge/environment-datapack-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

## 死亡榜


A sidebar scoreboard that shows how many times each player has died. Nothing to configure, nothing to run by hand — it sets itself up on load.<br>一个侧边栏计分板，显示每位玩家的死亡次数。不用配置、不用手动执行，加载时自动生效。

## What it does / 功能

- Creates the death_list objective (display name 死亡榜) on world load and pins it to the sidebar.
- 世界加载时创建 death_list 计分项（显示名 死亡榜），并挂到侧边栏。

| Setting / 设置 | Value / 值 |
| --- | --- |
| Objective / 计分项 | `death_list` |
| Display name / 显示名 | `死亡榜` |
| Criterion / 统计类型 | `deathCount` |
| Display slot / 显示位置 | `sidebar` |

## Compatibility / 兼容性

Minecraft Java Edition **1.21 – 26.3** (data pack format 48 – 121)<br>Minecraft Java 版 **1.21 – 26.3**（数据包格式 48 – 121）

## Installation / 安装

1. Drop the folder into `saves/<world>/datapacks/` (singleplayer) or `<server>/world/datapacks/`.<br>把文件夹放进 `saves/<存档>/datapacks/`（单人）或 `<服务器>/world/datapacks/`。
2. Run `/reload`, or just restart the world.<br>执行 `/reload`，或直接重启世界。
3. Check `/scoreboard objectives list` — `death_list` should be there.<br>用 `/scoreboard objectives list` 检查，应能看到 `death_list`。

## Customization / 自定义

Edit both lines in `data/minecraft/function/death_list.mcfunction`:<br>改 `data/minecraft/function/death_list.mcfunction` 里的两行：

```
scoreboard objectives add <name> deathCount "<显示名>"
scoreboard objectives setdisplay sidebar <name>
```

Renaming does not delete the old objective — clear it with `/scoreboard objectives remove <old name>`.<br>改名不会自动删除旧计分项，需要手动 `/scoreboard objectives remove <旧名字>`。

## Notes / 注意

- Reloading again prints `An objective already exists by that name` in the log. It is harmless and does not reset anyone's count.
- 再次加载时日志会打印 `An objective already exists by that name`，无害，也不会把任何人的计数清零。
- The function lives in the `minecraft` namespace, so its id is `minecraft:death_list`.
- 函数位于 `minecraft` 命名空间，id 为 `minecraft:death_list`。
- No mods required — pure vanilla scoreboard.
- 不需要任何模组，纯原版计分板。

## Repository layout / 仓库结构

```
pack.mcmeta
data/minecraft/function/death_list.mcfunction
data/minecraft/tags/function/load.json
```

## License / 许可

MIT


## Links / 链接

- Modrinth: https://modrinth.com/datapack/death_list
- CurseForge: https://www.curseforge.com/minecraft/data-packs/death-list
