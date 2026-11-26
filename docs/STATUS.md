# 演练进度

更新日期：2026-11-27（北京时间）。以下“完成”只代表相应步骤；首次真实 OIDC 发布尚未执行。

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
| 人工候选确认 | 用户已要求继续演练 | 下载候选的校验和安装调用检查再次通过 |
| 人工发布两个 0.0.0 | 完成，registry 已回读 | 两包 0.0.0 存在，主包依赖子包 0.0.0，special 指向 0.0.0 |
| 人工配置两个 Trusted Publisher | 用户确认完成 | 主包网页字段已核对；真实身份授权仍需实际发布验证 |
| GitHub Release 上传 0.0.1 | 完成 | [npm-0.0.1-b1](https://github.com/qiaojin923/npm-oidc-release-lab/releases/tag/npm-0.0.1-b1)，两份原始 tgz 与 SHA256SUMS |
| 助手提前启动的 dry run | 等待用户取消后亲自重做 | [运行 45856409030](https://github.com/qiaojin923/npm-oidc-release-lab/actions/runs/45856409030) |
| 用户亲自上传 / 预览 / 发布 | 等待用户操作 | 按 RUNBOOK.md 第 6 节，使用新 tag npm-0.0.1-b1-manual |
| 首次真实 OIDC 发布 | 等待用户操作 | 尚未启动真实发布 |
| 错误身份拒绝 / 审批拒绝 | 尚未执行 | 见 RUNBOOK.md 第 7 节 |
| 中途失败恢复 | 尚未执行 | 见 RUNBOOK.md 第 7 节 |

两个包：`qiaojin-oidc-lab-sdk` 与 `@qiaojin/oidc-lab-core`。npm 首发与信任配置由用户完成；助手没有代点审批或创建 npm token。

构建产物来自代码提交 `8407bceedd833cceb92a65c0e18501ed8b5df612`。此后的手册/状态更新不重新打包候选；已经验收的 tgz 应继续复用。

用户已明确要求亲手完成演练操作：上传、触发 workflow、审批等由用户执行，助手提供命令并只读检查结果。提前上传的 Release 和等待审批的运行已如实记录，后续不由助手代执行。
