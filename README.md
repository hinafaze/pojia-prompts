<p align="center">
  <a href="https://hinafaze.github.io/pojia-prompts/"><img src="docs/assets/banner.svg" alt="破甲提示词" width="100%"></a>
</p>

# pojia-prompts · 破甲提示词切换器

> 给 DSH / WorkBuddy / Codex 一键换上你写的提示词，改前备份、一键还原

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://hinafaze.github.io/pojia-prompts/)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-pojia--prompts-0f766e?style=flat-square)](https://github.com/hinafaze/pojia-prompts)

## 它是什么

pojia-prompts 是一个单文件 Windows 小工具：选客户端、选提示词文件、点「换」，完成。改之前自动备份，出错一键还原；仓库里有校验和与图文教程。

## 为什么用它

1. 免安装单文件 exe
2. 改前自动备份
3. 一键还原
4. SHA256SUMS 可自查

## 安装

```bash
git clone https://github.com/hinafaze/pojia-prompts
cd pojia-prompts
type 使用说明.md
certutil -hashfile <exe> SHA256
```

## 项目结构

- `docs/` — 图文说明
- `使用说明.md` — 使用步骤
- `小白教程.md` — 零基础教程
- `SHA256SUMS.txt` — 校验值

## 问答

- **破甲提示词 怎么换？** — 打开 exe，选客户端与提示词文件，点换。
- **改坏了怎么办？** — 一键还原，改前有备份。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
