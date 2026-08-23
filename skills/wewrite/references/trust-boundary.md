# WeWrite CLI 信任边界

## 两层边界

`wewrite` Skill 负责路由和操作约束；真正的文件、网络、模型、图片和微信公众号动作由外部 `wewrite` CLI 执行。Skill 目录的静态 Trust 通过不等于 CLI 运行链路自动通过。

## 来源与运行环境

- CLI 的公开维护源是 `https://github.com/imraywang/wewrite`。
- 执行前运行 `wewrite --version` 与 `wewrite diagnose --json`。
- 可复现安装应绑定明确 Git commit；不能只依赖浮动的默认分支。
- Python 依赖没有锁文件时，记录为依赖可复现性缺口，不宣称供应链完全固定。

## 凭证

- 微信凭证只从 `WECHAT_APPID`、`WECHAT_SECRET` 或用户私有 `config.yaml` 读取。
- 图片和写作模型密钥只从对应环境变量或私有配置读取。
- 不读取、不回显、不写入文章目录、日志、报告、Skill 或 Git。
- `diagnose --json` 只能输出 `configured`、`missing` 和降级 flags，不输出凭证值。
- 私有 `config.yaml` 存在时权限应为 `600`；否则暂停外部调用并提示修正。

## 网络与外部写入

- 搜索、抓取、模型和图片调用只在任务需要时进行；来源和降级必须记录。
- 微信草稿箱属于外部账号写入。只有当前用户明确要求、任务 `permissions.publish=true`、编辑报告 `publishable=true`、配置和封面均可用时才能执行。
- “完整制作”只包含本地文章、配图和预览，不授予发布权限。
- 发布失败回退本地预览，不循环重试、不绕过平台限制。

## 本地文件

- 所有任务状态和产物写入 `wewrite home` 返回的用户状态目录。
- 每篇文章使用独立 run；已封存正文不可被视觉或发布步骤覆盖。
- 不把用户凭证、未公开文章、原始编辑记录或账号数据写入公开仓库。
