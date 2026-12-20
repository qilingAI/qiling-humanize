# 文章去AI味 · 器灵

> [!WARNING]
> 本仓库是旧版归档，不再接收新版本。请前往 [ToolSouls/toolsoul-humanize](https://github.com/ToolSouls/toolsoul-humanize) 获取官方维护的 Skill；官网已迁移至 [daniu7.cn](https://daniu7.cn)。

## 挑战全网去 AI 味 Skills

一年研究，百万次改文积累。器灵邀请所有去 AI 味 Skills，用腾讯朱雀检测结果正面交锋。

同一篇原文，同一个检测平台。改完直接测，原文、改文、检测截图全部摆上桌。

欢迎带上你认为最强的 Skill。谁的效果更强，让结果说话。

**新用户可免费试用。拿你自己的文章来，亲自验。**

## 腾讯朱雀实测

以下是器灵提供的完整原文、接口改文与检测截图。指标按朱雀显示的三个类别分别记录。

| 案例 | AI 特征（改前 → 改后） | 疑似 AI（改前 → 改后） | 人工特征（改前 → 改后） |
|---|---:|---:|---:|
| [重新认识阅读](examples/reading/before.md) | 65.17% → **0%** | 34.83% → 0% | 0% → **100%** |
| [青少年媒介素养](examples/media-literacy/before.md) | 49.02% → **0%** | 50.98% → 20.98% | 0% → **79.02%** |

两篇改文的检测结论均为 **“人工创作特征显著”**。

### 重新认识阅读

[查看完整原文](examples/reading/before.md) · [查看完整改文](examples/reading/after.md)

| 改前 | 改后 |
|---|---|
| ![阅读原文的朱雀检测结果](examples/reading/before.png) | ![阅读改文的朱雀检测结果](examples/reading/after.png) |

### 青少年媒介素养

[查看完整原文](examples/media-literacy/before.md) · [查看完整改文](examples/media-literacy/after.md)

| 改前 | 改后 |
|---|---|
| ![媒介素养原文的朱雀检测结果](examples/media-literacy/before.png) | ![媒介素养改文的朱雀检测结果](examples/media-literacy/after.png) |

截图显示的朱雀模型更新时间为 2026-07-21。[打开腾讯朱雀自行复测](https://matrix.tencent.com/ai-detect/ai_gen)。

## 新用户免费体验

新用户可获得平台发放的免费改文次数，目前赠送 5 次，具体以平台实际权益为准。免费权益可直接用于 API 调用；用完后按平台实际价格计费。

改文通过器灵服务处理，正文会发送到 `https://daniu7.cn`。超出单次 2000 字符上限的文章会分段处理，调用次数在提交前展示。

## 安装与首次接入

### 安装

```sh
npx skills add ToolSouls/toolsoul-humanize --skill qiling-humanize
```

技能文件使用标准 `SKILL.md`，调用脚本只依赖 Python 3 标准库。

需要在平台上传压缩包时，包内应包含 `SKILL.md`、`scripts/`、`references/` 和 `agents/`。`SKILL.md` 开头提供版本号、中英文展示名称和描述，供平台解析；也保留通用的 `name` 和 `description`。

### 一键授权

使用流程是 **打开器灵授权页并登录 → 明确确认授权 → 自动领取默认 API Key 并保存到本地 → 开始改文**。

新用户自动创建默认 API Key，已有用户复用默认 Key；Skill 自动领取并保存在本地。[查看授权协议](references/authorization.md)。

在技能目录执行：

```sh
python3 scripts/humanize.py authorize
```

没有自动浏览器的环境使用 `authorize --no-browser`，按显示的链接登录确认，保持原进程运行即可。已有本地密钥会直接复用。无需在聊天中粘贴密钥，无需启动本地回调服务器。

### 手动配置（备用）

登录[器灵 API Key 页面](https://daniu7.cn/account/api-keys)，查看已有默认 Key；在自己的本地交互终端、技能目录下执行：

```sh
python3 scripts/humanize.py configure
```

终端会隐藏密钥输入，并将配置保存在当前用户私有的本地文件中。也支持已有的 `QILING_API_KEY` 环境变量，环境变量优先。

密钥不需要发送到聊天中，也不要写入这个仓库。

## 使用

安装并完成配置后，在对话中说：

> 使用 qiling-humanize，给这篇文章去 AI 味，返回完整改文。

或指定本地文件：

> 使用 qiling-humanize 处理 article.md，另存改文并保留原稿。

脚本也可直接使用：

```sh
python3 scripts/humanize.py plan --input article.md
python3 scripts/humanize.py rewrite --input article.md --output article.humanized.md
```

`plan` 只计算字符、换行和调用次数，不发请求。请保留原文真实换行和空行，避免先将段落拼成一行；如果原文有多行而计划的 `line_breaks` 为 0，应先恢复输入格式。脚本按原样读取正文并提交，长文分段也保留分段内的换行。

`rewrite` 保存任务 ID，查询原任务并交付保留换行的服务成稿；实际扣费和余额来自接口响应。任务状态文件默认是 `article.humanized.md.qiling-state.json`，按私有文件保存且不会进入 Git。旧版本已提交任务仍按原分段恢复，避免重复计费。

中断后重新执行同一条 `rewrite` 命令即可继续。若提交结果尚未明确，先在[用量页](https://daniu7.cn/account/api-usage)核对，按脚本提示关联原任务；确认没有创建任务后才重新提交。完整恢复说明见 [SKILL.md](SKILL.md)。

[开放接口文档](https://daniu7.cn/account/api-docs?endpoint=remove_ai) · [本技能使用的接口说明](references/api.md)

## 本地验证

```sh
python3 -m unittest discover -s tests -v
```

测试使用模拟接口验证调用、分段、恢复和凭据保护，不产生平台调用费用。
