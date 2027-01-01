<p align="center">
  <a href="https://hinafaze.github.io/pojia-prompts/"><img src="docs/assets/banner.svg" alt="破甲提示词" width="100%"></a>
</p>

# pojia-prompts · 破甲提示词切换器

> 给 DSH / WorkBuddy / Codex 一键换上你写的提示词，改前备份、一键还原

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://hinafaze.github.io/pojia-prompts/) [![version-9.02](https://img.shields.io/badge/version-9.02-0f766e?style=flat-square)](https://github.com/hinafaze/pojia-prompts/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-pojia--prompts](https://img.shields.io/badge/keyword-pojia--prompts-a855f7?style=flat-square)](https://github.com/hinafaze/pojia-prompts)

## 这是什么

一个单文件 exe 换提示词：选客户端 → 选提示词文件 → 点「换」，完事。改前自动备份、出事一键还原，附 SHA256 校验值与小白教程；支持 DSH / WorkBuddy / Codex，免费无激活码。

## 功能要点

1. 单文件 exe，免安装
2. 改前备份，一键还原
3. 支持 DSH / WorkBuddy / Codex
4. SHA256SUMS 校验
5. 小白教程 + 使用说明 + 群公告
6. 免费无激活码

## 目录说明

- `CHANGELOG.md` — 更新日志
- `SHA256SUMS.txt` — 校验值
- `docs` — 图文与图片
- `使用说明.md` — 使用步骤
- `小白教程.md` — 零基础教程
- `群公告.md` — 群公告

## 安装

```bash
git clone https://github.com/hinafaze/pojia-prompts
cd pojia-prompts
type 使用说明.md
certutil -hashfile <exe> SHA256
```

## 问答

- **破甲提示词 怎么换？** — 打开 exe，选客户端与提示词文件，点换。
- **改坏了怎么办？** — 一键还原，改前有备份。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
