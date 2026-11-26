# 演练进度

记录日期：2026-11-26。以下“完成”只代表相应步骤，真实 OIDC 尚未执行。

| 步骤 | 状态 | 证据 |
| --- | --- | --- |
| 独立公开仓库 | 完成 | [qiaojin923/npm-oidc-release-lab](https://github.com/qiaojin923/npm-oidc-release-lab) |
| 发布助手本地测试 | 完成，7/7 | 临时 tgz、依赖顺序、输入限制、字节校验、部分失败恢复 |
| GitHub runner 发布助手测试 | 完成 | [成功运行 45851330925](https://github.com/qiaojin923/npm-oidc-release-lab/actions/runs/45851330925) |
| GitHub 构建 / pack / 消费者验证 0.0.0 | 完成 | [成功运行 45851416190](https://github.com/qiaojin923/npm-oidc-release-lab/actions/runs/45851416190) |
| GitHub 构建 / pack / 消费者验证 0.0.1 | 完成 | [成功运行 45851448665](https://github.com/qiaojin923/npm-oidc-release-lab/actions/runs/45851448665) |
| CI artifact 下载 | 完成 | 本地 downloads/seed 与 downloads/candidate |
| 下载后的 SHA256 与安装调用检查 | 完成 | 两批 tgz 安装后输出 Hello, release lab! |
| 源码 / Git 提交元数据 / CI tgz 内容检查 | 完成，指定内容零命中 | 全新 Git 历史，提交使用 GitHub noreply 邮箱 |
| Environment 门禁配置 | 完成 | npm-production；只允许 main；required reviewer=qiaojin923；允许自己审批 |
| 人工 demo 验收 | 等待你操作 | 见 RUNBOOK.md 第 3 节 |
| 人工发布两个 0.0.0 | 等待你操作 | 见 RUNBOOK.md 第 4 节 |
| 人工配置两个 Trusted Publisher | 等待你操作 | 见 RUNBOOK.md 第 5 节 |
| GitHub Release 上传 0.0.1 | 等待验收和 npm 设置 | 未上传 |
| OIDC dry run / 人工批准 / 首次真实发布 | 等待前置步骤 | 未启动发布 workflow |
| 错误身份拒绝 / 审批拒绝 | 尚未执行 | 见 RUNBOOK.md 第 7 节 |
| 中途失败恢复 | 尚未执行 | 见 RUNBOOK.md 第 7 节 |

两个包：`qiaojin-oidc-lab-sdk` 与 `@qiaojin/oidc-lab-core`。准备时查询两包均为 npm 404；可用性检查不预留包名。没有运行 npm publish、配置 npm trust、代点审批或创建 npm token。

构建产物来自代码提交 `8407bceedd833cceb92a65c0e18501ed8b5df612`。此后的手册/状态更新不重新打包候选；已经验收的 tgz 应继续复用。
