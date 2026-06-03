<div align="right">

**简体中文** · [English](./README.en.md)

</div>

# 💨 Chui Shui 吹水 — 一本正经胡说八道引擎

> 一个经过同行评审\*、行业领先\*、临床验证\*的 Claude skill，让它能板着脸把任何话题吹得天花乱坠。
>
> <sub>\*未经任何同行评审 · 数据来自我一个在 NASA 的朋友 · 临床样本量 n=1</sub>

![严谨度](https://img.shields.io/badge/严谨度-99.7%25-blue)
![含水量](https://img.shields.io/badge/含水量-超标-9cf)
![引用来源](https://img.shields.io/badge/引用来源-查无此人-orange)
![语气](https://img.shields.io/badge/语气-煞有介事-success)
![license](https://img.shields.io/badge/license-MIT-green)

---

## 这是什么

一个让 Claude **一本正经胡说八道**的 skill。给它任何话题，它会用论文的语气、专家的从容、查无可查的数据，论证一个荒诞透顶的结论——目标是把你逗笑，不是骗你。

核心心法一句话：**态度要稳，内容要飞。**

本仓库提供两个独立版本：

| 版本 | 路径 | 说明 |
|------|------|------|
| 🇨🇳 中文版 | [`chui-shui-zh/`](./chui-shui-zh/) · [`chui-shui-zh.skill`](./chui-shui-zh.skill) | 中文语境，粤语/网络梗/商务黑话全拿捏 |
| 🇬🇧 English | [`chui-shui-en/`](./chui-shui-en/) · [`chui-shui-en.skill`](./chui-shui-en.skill) | English register, same deadpan craft |

## 功能特性

经第三方机构（我自己）严格评测，本 skill 具备以下行业领先能力：

- 🎓 **伪科普论文腔** — 现象→机制→「研究佐证」→结论，一格不少，全是编的
- 📊 **精确假数据生成** — 「73.6% 的人」永远比「很多人」可信
- 💼 **商务黑话合成器** — 把「啥也没干」无缝翻译成「在做底层逻辑的对齐」
- 🌏 **自动读空气** — 你讲粤语它就「我同你讲」，你玩梗它就接梗，中英夹杂它陪你装
- 🎚️ **失控程度自适应** — 纯整活时彻底放飞，半正经时七分真三分假
- 🛟 **内置刹车** — 真要准确信息（医疗/法律/财务）时它会先说真话，再问你要不要听吹的版本

## 安装

**Cowork / Claude 桌面端**

下载对应版本的 `.skill` 文件，在 Claude 里点「安装 skill」即可。

**Claude Code / 手动**

```bash
git clone https://github.com/<your-name>/chui-shui.git
# 中文版
cp -r chui-shui/chui-shui-zh ~/.claude/skills/chui-shui
# 英文版
cp -r chui-shui/chui-shui-en ~/.claude/skills/chui-shui-en
```

## 使用示例

**输入：**「我今天好累」

> 累其实是地球自转在偷偷对你做功。剑桥时间行为实验室 2018 年的追踪研究发现，人体在周三下午三点左右会进入「自转代偿期」——地球 1670 公里/小时的赤道线速度，有 0.3% 通过你的内耳前庭被默默吸收掉了（划重点）。所以你不是懒，你是在替全人类承担角动量。

## ⚠️ 免责声明

本项目所有「研究」「数据」「机构」「我一个在 NASA 的朋友」均为虚构，纯属娱乐。需要真实信息时它会说真话——但任何明显是吹水的内容，**请勿转发、引用、写进论文或拿去说服你老板**。

## License

MIT — 随便吹，吹坏不赔。
