# npm OIDC 发布演练操作手册

本仓库只使用两个独立测试包。**首次版本由你手动发布，之后你配置 npm 信任，我们再一起执行 GitHub 发布。** 每个阶段都标明谁操作。

## 1. 本次演练的固定信息

| 项目 | 实际值 |
| --- | --- |
| GitHub 仓库 | `qiaojin923/npm-oidc-release-lab` |
| 本地目录 | `/Users/admin/Desktop/ai-workflow/npm-oidc-release-lab` |
| npm 登录用户名 | `qiaojin` |
| 主包 | `qiaojin-oidc-lab-sdk` |
| 主包依赖的子包 | `@qiaojin/oidc-lab-core` |
| 手动初始化版本 | 两包均为 `0.0.0` |
| 首次 OIDC 演练版本 | 两包均为 `0.0.1`，主包精确依赖子包 `0.0.1` |
| npm 演练通道 | `special` |
| 发布 workflow 文件名 | `publish-ng.yml` |
| GitHub Environment | `npm-production` |
| 可发布分支 | `main` |

`release_tag` 是 GitHub 上本批产物的存放位置，例如 `npm-0.0.1-b1`；`dist_tag` 是 npm 的安装通道，这里使用 `special`。实际包版本来自 tgz 内的 package.json，不由两个 tag 字段修改。

本仓库有两个相互独立的入口：

- **Build rehearsal candidate**（`build-candidate.yml`）：模拟构建系统，生成 dist、从 dist 执行一次 npm pack、生成 SHA256SUMS、验证消费者，再保存 Actions artifact。没有 OIDC 发布权限。
- **Publish demo packages to npm**（`publish-ng.yml`）：下载已经上传的 Release 资产，校验并 OIDC publish。不重新 build、pack 或做消费者测试。

## 2. 已由助手准备的内容

仓库、源码、发布脚本、构建 workflow、初始候选和本手册由助手准备。实际构建运行链接与下载结果见 [STATUS.md](STATUS.md)。

GitHub Environment 已设置：仅允许 main，required reviewer 为 `qiaojin923`。为了这次单账号演练，允许自己批准自己启动的运行；这会真实展示 Waiting / Approve / Reject 的审批过程。若要验证双人放行，在仓库 Settings → Environments → npm-production 将 reviewer 改为另一位实际协作者，并启用 Prevent self-review。该调整由你人工完成。

没有配置任何 npm token，也不会替你完成本地 npm 登录、手动首发、npm Trusted Publisher 设置或 Environment 审批。

## 3. 人工验收候选（你操作）

进入仓库：

```bash
cd /Users/admin/Desktop/ai-workflow/npm-oidc-release-lab
```

助手将两个 GitHub 构建的 artifact 分别下载到：

```text
downloads/
  seed/                       # GitHub 构建的 0.0.0
    npm-tgz/
      qiaojin-oidc-lab-core-0.0.0.tgz
      qiaojin-oidc-lab-sdk-0.0.0.tgz
      SHA256SUMS
    packages/{core,sdk}/dist/
    demo/index.html
  candidate/                  # GitHub 构建的 0.0.1
    npm-tgz/
      qiaojin-oidc-lab-core-0.0.1.tgz
      qiaojin-oidc-lab-sdk-0.0.1.tgz
      SHA256SUMS
    packages/{core,sdk}/dist/
    demo/index.html
```

确认两个构建都成功，再在本机验证下载完整：

```bash
(cd downloads/seed/npm-tgz && shasum -a 256 -c SHA256SUMS)
(cd downloads/candidate/npm-tgz && shasum -a 256 -c SHA256SUMS)
```

所有文件应显示 `OK`。查看 demo：

```bash
python3 -m http.server 8765 --directory downloads/candidate
```

浏览器打开 <http://localhost:8765/demo/>，应显示 `Release lab 0.0.1` 和 **Hello, release lab!**。看完在终端 Ctrl+C 关闭服务。不要直接双击 HTML，模块需要通过 HTTP 加载。

如需再验证 tgz 安装和主包对 scoped 子包的调用：

```bash
node scripts/check-candidate.mjs downloads/candidate/npm-tgz
```

预期输出 `Consumer verified: Hello, release lab!`。它只在临时目录安装包并执行调用，不发布 npm。

## 4. 手动首次发布 0.0.0（你操作；先子包后主包）

先登录并确认用户名：

```bash
npm login --auth-type=web --registry=https://registry.npmjs.org/
npm whoami --registry=https://registry.npmjs.org/
```

浏览器中的登录、2FA/安全确认由你完成。`whoami` 应输出 **qiaojin**；账号不对时先切换。不要把登录 token 或验证码粘贴到聊天或仓库。

发布构建出来的原始 tgz，**先子包**：

```bash
npm publish ./downloads/seed/npm-tgz/qiaojin-oidc-lab-core-0.0.0.tgz --access public --tag special --ignore-scripts --provenance=false --registry=https://registry.npmjs.org/
```

成功后再发主包：

```bash
npm publish ./downloads/seed/npm-tgz/qiaojin-oidc-lab-sdk-0.0.0.tgz --access public --tag special --ignore-scripts --provenance=false --registry=https://registry.npmjs.org/
```

上述两条是真实 npm 首发命令；如果提示 OTP/2FA，请按 npm 指示由你完成。若提示同版本已存在，先核实是不是你已经发成功，不要换文件硬覆盖。包名可用性检查只是准备时的查询，不构成包名预留。

回读确认：

```bash
npm view @qiaojin/oidc-lab-core@0.0.0 version repository.url --registry=https://registry.npmjs.org/
npm view qiaojin-oidc-lab-sdk@0.0.0 version dependencies repository.url --registry=https://registry.npmjs.org/
npm dist-tag ls @qiaojin/oidc-lab-core --registry=https://registry.npmjs.org/
npm dist-tag ls qiaojin-oidc-lab-sdk --registry=https://registry.npmjs.org/
```

应看到两个版本为 `0.0.0`，主包依赖 `@qiaojin/oidc-lab-core: 0.0.0`，repository 为本测试仓库，`special: 0.0.0`。

**完成后告诉助手“两个 0.0.0 已手动发布”即可；不需要发送任何凭据。** 助手会只读检查 registry。

## 5. 配置两个包的 npm Trusted Publisher（你操作）

推荐命令行配置。以下命令由你执行，助手不代替登录、2FA 或修改 npm 信任。

### 5.1 前置检查

两个包必须已完成第 4 节的 `0.0.0` 首发，你的 npm 账号 `qiaojin` 必须有写权限，并且账号已启用 2FA。`gh auth login` 的登录态不能替代 npm 登录。

本机 npm 10.9.2 不提供这里需要的 trust 命令；以下通过 `npx` 临时运行固定的 npm 11.21.0，无需全局升级。命令和参数已用该版本随包提供的 `npm-trust.md` 及 `trust github/list/revoke --help` 核对。npm trust 要求 npm 11.15.0 或以上。

```bash
cd /Users/admin/Desktop/ai-workflow/npm-oidc-release-lab
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 login --auth-type=web --registry=https://registry.npmjs.org/
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 whoami --registry=https://registry.npmjs.org/
```

`whoami` 应返回 `qiaojin`；已登录且账号正确时可跳过 login。未开启 2FA 时，先执行以下命令并按交互提示完成设置；也可以到 npm 账号设置完成：

```bash
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 profile enable-2fa auth-and-writes --registry=https://registry.npmjs.org/
```

### 5.2 分别创建两个包的信任

先配置子包：

```bash
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 trust github @qiaojin/oidc-lab-core \
  --repository=qiaojin923/npm-oidc-release-lab \
  --file=publish-ng.yml \
  --environment=npm-production \
  --allow-publish \
  --registry=https://registry.npmjs.org/
```

成功后配置主包：

```bash
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 trust github qiaojin-oidc-lab-sdk \
  --repository=qiaojin923/npm-oidc-release-lab \
  --file=publish-ng.yml \
  --environment=npm-production \
  --allow-publish \
  --registry=https://registry.npmjs.org/
```

按命令提示确认，并由你完成可能弹出的浏览器验证或 2FA。外层 `npx --yes` 仅确认运行指定 npm 版本；这里未给内层 trust 加 `--yes`，因此仍保留创建配置的确认。

**两个包都要配，主包配置不会自动授权子包。** `qiaojin923` 是 GitHub 用户名，`qiaojin` 是 npm 用户名；`--file` 只填文件名，不带 `.github/workflows/`。`--allow-publish` 授予本流程使用的直接发布权限，不需要 `--allow-stage-publish`。这两条命令只建立信任，不会发布包，也不用把本地 npm token 放进 GitHub。

### 5.3 回读确认

```bash
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 trust list @qiaojin/oidc-lab-core --json --registry=https://registry.npmjs.org/
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 trust list qiaojin-oidc-lab-sdk --json --registry=https://registry.npmjs.org/
```

逐一核对 GitHub 仓库、workflow、Environment 以及 publish 权限是否与上面一致。不要只确认命令退出成功。

如果提示已存在配置，先用 `trust list` 查看：配置正确则直接保留；确需替换时，取查询返回的实际 ID，撤销对应配置后，再执行第 5.2 节对应包的创建命令。以下是子包示例，`TRUST_ID` 必须替换，主包操作时同时更换包名：

```bash
npx --yes --registry=https://registry.npmjs.org/ npm@11.21.0 trust revoke @qiaojin/oidc-lab-core --id=TRUST_ID --registry=https://registry.npmjs.org/
```

### 5.4 网页备用入口

如命令行验证无法完成，分别打开两个包页面 → Settings → Trusted Publisher，选择 GitHub Actions：

- <https://www.npmjs.com/package/@qiaojin/oidc-lab-core>
- <https://www.npmjs.com/package/qiaojin-oidc-lab-sdk>

| npm 设置字段 | 填什么 |
| --- | --- |
| Organization or user | `qiaojin923`（GitHub 用户名，和 npm 用户名不同） |
| Repository | `npm-oidc-release-lab` |
| Workflow filename | `publish-ng.yml`（只填文件名，不带目录） |
| Environment name | `npm-production` |
| Allowed actions | 勾选 **Allow npm publish**；仅有 npm stage publish 不够 |
| Allow npm dist-tag | 本演练不调用独立 dist-tag 管理命令，可不勾选 |

保存每个包的配置。不要把 `build-candidate.yml` 填成发布 workflow。新配置创建后应在 **2 天内完成首次成功的 OIDC 发布**；过期则删除重建。

**完成后告诉助手“两个包的信任已配置，可以演练 0.0.1”。** 助手随后才能启动真实 GitHub 发布；此时还没有任何 GitHub npm 发布被执行。

## 6. 上传现成 tgz、先预览、再 OIDC 发布（助手执行；审批由你操作）

确认你的候选验收和两份 npm 信任都完成后，助手执行以下原有发布入口。你也可以在本地亲自执行相同命令：

```bash
node scripts/npm-release/release.mjs upload ./downloads/candidate/npm-tgz npm-0.0.1-b1
node scripts/npm-release/release.mjs start ./downloads/candidate/npm-tgz npm-0.0.1-b1 special --dry-run
```

upload 创建普通 GitHub Release，不标记 Latest；不会锁死 tag/资产。start 自动传入 SHA256SUMS 的摘要，无需手工编辑 manifest 或提交发布 PR。

**人工审批**：打开仓库 → Actions → 对应运行。如果显示 Waiting，点击 **Review deployments**，勾选 `npm-production`，点击 **Approve and deploy**。dry run 也需要审批。这里的批准由你完成，助手不代点。

预览应显示：

```text
@qiaojin/oidc-lab-core   0.0.1   publish
qiaojin-oidc-lab-sdk     0.0.1   publish
```

dry run 不会请求 npm publish，不能据此认定 OIDC 通过。预览成功后再执行真实发布：

```bash
node scripts/npm-release/release.mjs start ./downloads/candidate/npm-tgz npm-0.0.1-b1 special
```

再次由你批准 Environment。runner 通过自己的 OIDC 身份发布，子包先发、主包最后；没有读取你的本地 npm 登录。

助手随后检查 Actions 全绿、两包 `0.0.1` 存在、special 指向 `0.0.1`，并只安装主包的指定版本验证 npm 自动解析子包。可手动回读：

```bash
npm view @qiaojin/oidc-lab-core@0.0.1 version --registry=https://registry.npmjs.org/
npm view qiaojin-oidc-lab-sdk@0.0.1 version dependencies --registry=https://registry.npmjs.org/
npm dist-tag ls @qiaojin/oidc-lab-core --registry=https://registry.npmjs.org/
npm dist-tag ls qiaojin-oidc-lab-sdk --registry=https://registry.npmjs.org/
```

全部成功后再用相同文件执行一次 start，应均显示 `reuse`，不会再次 publish。

## 7. 允许 / 拒绝 / 中途失败恢复（首次成功后逐项进行）

这部分只在本测试仓库和两个测试包执行。每次由助手准备新候选、上传和启动，**npm 配置改动与每次 Environment 批准/拒绝由你操作**。需要写入 npm 的负向测试必须使用尚未发布的新版本；用已成功的 0.0.1 重试只会 reuse，不能测试身份拒绝。

### 7.1 Environment 拒绝

助手对新候选启动 dry run。你在 Review deployments 点击 **Reject**。运行应停止；npm 不出现新版本。随后重新 start 并 Approve，应进入计划检查。

### 7.2 错误 workflow 和错误 Environment

助手构建、下载、验收并上传 `0.0.2`，Release tag 为 `npm-0.0.2-b2`。你先改子包的 npm trust：

1. 暂时删除子包原正确配置，避免仍有其他正确配置授权。新建 GitHub Publisher，其他字段保持原值，Workflow filename 故意填 `denied.yml`，并允许 npm publish。
2. 告诉助手已改错 workflow。助手以 0.0.2 的同一批文件启动真实发布，你批准 Environment；应在子包 npm publish 时拒绝，主包也未发布。
3. 由你删除错误配置，再新建：workflow 恢复 `publish-ng.yml`，Environment 故意填 `npm-denied`。重复真实 start 和人工批准；应再次拒绝。
4. 若要验证错误 repository，也可以在同一子包配置中改填另一个测试 repository，保持没有正确配置同时存在；运行同样应拒绝。不要让错误 repository 指向工作仓库。

助手检查每次 Actions 错误和 npm 状态，区分身份拒绝与网络/输入失败。dry run 全绿不算负向验证完成。

### 7.3 子包成功、主包失败，再恢复

仍使用未完整发布的同一批 `0.0.2`：

1. **你操作**：将子包 trust 恢复第 5 节的正确值；将主包 trust 改为错误 `denied.yml`，不要保留主包其他正确配置。
2. **助手操作**：以同一批文件真实 start；**你审批**。预期子包成功发布 0.0.2，主包被拒绝。
3. **你操作**：恢复主包正确 trust，并告诉助手已恢复。
4. **助手操作**：相同文件重试；**你审批**。预期子包显示 reuse、主包 publish 成功。
5. 再次相同文件 start；均 reuse。助手回读两个包和 special，并保存运行链接。

### 7.4 资产替换检测（可选）

助手用新的 `0.0.3` 候选启动 dry run，在审批等待期间准备一份与启动摘要不一致的测试资产；你确认替换后再批准运行。预期发布前摘要失败且 npm 不出现 0.0.3。恢复原始已验收资产后从本地目录重新 start。此演练与身份拒绝分开进行，避免混淆结果。

## 8. 日常纠错和新的候选构建

- 修改 GitHub Release/tag 不会修改已经发布的 npm 版本；npm 同名同版本不能覆盖。
- 网络超时或部分成功，先查看 registry，再用同一批文件 start；不要重新 pack 已验收候选。
- 上传中断留下不完整 Release，删除该测试 Release 后重新 upload，或用新 Release tag。
- 新版本由独立构建 workflow 生成：

```bash
gh workflow run build-candidate.yml --repo qiaojin923/npm-oidc-release-lab --ref main -f version=0.0.2
gh run list --repo qiaojin923/npm-oidc-release-lab --workflow build-candidate.yml --limit 5
```

运行全绿后，以其实际 run ID 下载：

```bash
gh run download RUN_ID --repo qiaojin923/npm-oidc-release-lab --name candidate-0.0.2 --dir downloads/0.0.2
node scripts/check-candidate.mjs downloads/0.0.2/npm-tgz
node scripts/npm-release/release.mjs upload ./downloads/0.0.2/npm-tgz npm-0.0.2-b2
```

`RUN_ID` 必须替换为刚成功的构建编号。本地需要重新生成候选时可用 `node scripts/build-candidate.mjs 0.0.2`；正式演练优先消费 GitHub 构建 artifact，以验证构建与发布的交接。

参考：[npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/)、[GitHub deployment approvals](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/reviewing-deployments)。
