> [!IMPORTANT]
> 金融技能已迁至 [wangyiyang/skills](https://github.com/wangyiyang/skills)，后续更新和问题反馈请前往新仓库。
> 安装命令：`npx skills add wangyiyang/skills --skill asymmetric-grid-strategy`。也可下载[分发包](https://github.com/wangyiyang/skills/blob/main/packages/asymmetric-grid-strategy.skill)。下文保留迁移前的说明。

# fin-agent-skills

金融 Agent Skills 集合。

## Skills

| Skill | 说明 |
|---|---|
| [asymmetric-grid-strategy](asymmetric-grid-strategy/) | 非对称网格交易策略信号生成器，根据持仓、收盘价、上一次操作直接计算今日买入/卖出份数 |

## 安装

将 `.skill` 文件放入 `~/.agents/skills/` 目录即可被自动加载。

## 回测数据

`asymmetric-grid-strategy-workspace/` 包含策略回测数据、脚本和报告，仅供研究参考。
