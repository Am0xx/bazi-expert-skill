# 八字排盘与对话解读

一个面向 Codex 的中文 Skill。Python 脚本根据公历出生日期、时间和城市计算四柱，默认做真太阳时校正，再给出节气、起运和大运信息。Codex 按技能说明解释日主旺衰、喜用神等传统概念，并用一两个问题跟你核对解释是否贴合实际。

## 在 Codex 里试用

需要 Python 3 和 Git。把下面这段话发给你要安装技能的那台电脑上的 Codex：

> 请从 https://github.com/wangsongqiao33-debug/bazi-expert-skill 安装 `bazi-expert`。将仓库克隆到我的用户技能目录 `~/.agents/skills/bazi-expert`，用 Python 安装该目录 `requirements.txt` 里的依赖，然后用 README 的虚构输入跑一遍排盘脚本。

安装后，在 Codex 会话里输入 `$bazi-expert`，先用虚构出生信息试用。若技能列表没有刷新，重启 Codex。

## 单独运行排盘脚本

在克隆后的仓库目录运行下列命令。示例使用虚构出生信息。

```sh
python -m pip install -r requirements.txt
python scripts/bazi_calculator.py --year 2000 --month 1 --day 15 --hour 12 --minute 0 --gender 男 --city 北京
```

命令输出 JSON。日期参数为公历，城市名称见 `references/cities.json`。如果出生时间靠近时辰或节气边界，地点、时间精度和不同排盘口径都可能影响输出。

传统命理可以当作文化体验或自我反思的素材。请自行决定是否把真实出生信息输入任何在线助理。
