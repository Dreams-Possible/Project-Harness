---
name: ssh-key-setup
description: 为 GitHub 或 GitLab 配置本机 SSH 密钥，用于生成密钥、添加公钥和验证 Git 访问。仅在用户要求配置 SSH 认证时使用。
---

# SSH 密钥配置

## 适用范围

为当前用户的本机环境配置 GitHub 或 GitLab 的 SSH 认证。支持复用已有密钥或生成新的 Ed25519 密钥，并指导将**公钥**添加到所选平台。

不要将私钥内容读取、打印、上传、写入仓库或加入 Git 暂存区。

## 开始前

1. 确认目标平台是 GitHub 还是 GitLab，以及用户是否要复用现有密钥。
2. 检查 `~/.ssh/` 中是否已有可用的 `.pub` 公钥；只列出文件名和公钥指纹，不显示私钥内容。
3. 任何生成密钥、修改 SSH 配置、向平台添加公钥或修改 Git remote 的动作，均须在执行前获得用户确认。

已有密钥可通过以下命令查看公钥指纹：

```bash
ssh-keygen -lf ~/.ssh/<key-name>.pub
```

## 生成密钥

优先使用 Ed25519。无特殊需求时，直接使用默认命令和默认路径：

```bash
ssh-keygen -t ed25519
```

- `-C "<email>"` 是可选的密钥注释，用于标识所属邮箱。
- `-f <key-path>` 是可选的输出路径；省略时默认写入 `~/.ssh/id_ed25519`。仅在用户需要区分多把密钥时，再指定自定义路径，例如：

```bash
ssh-keygen -t ed25519 -C "<email>" -f ~/.ssh/id_ed25519_<github-or-gitlab>
```

- 生成时会提示输入口令。若用户需要由 agent 频繁执行云端 Git 提交，建议选择空口令：agent 通常无法替用户交互输入口令。空口令会降低私钥泄露时的防护，须由用户自行确认取舍；口令输入不可回显，也不可要求用户在聊天中发送。
- 若所选目标路径已存在，停止并请用户选择复用、换名或自行备份；不得覆盖。
- 生成后仅显示公钥和指纹：

```bash
ssh-keygen -lf <key-path>.pub
cat <key-path>.pub
```

## 添加公钥到平台

只上传 `.pub` 公钥文件。优先使用用户已经登录的官方 CLI；CLI 不可用时，打开官方网页并由用户完成登录及最终保存。

### GitHub

若 `gh` 已登录：

```bash
gh ssh-key add <public-key-path> --title "<设备名>"
```

否则前往 GitHub 的 **Settings → SSH and GPG keys → New SSH key**，粘贴公钥，选择认证用途并保存。

### GitLab

若 `glab` 已登录：

```bash
glab ssh-key add <public-key-path> --title "<设备名>"
```

否则前往 GitLab 的 **Preferences → SSH Keys**，粘贴公钥、设置标题和有效期（如团队要求），然后保存。

## 验证

平台保存公钥后测试认证：

```bash
ssh -T git@github.com
ssh -T git@gitlab.com
```

首次连接时先核验主机指纹，再确认。成功认证的 SSH 测试可能以非零退出状态结束；依据输出的认证结果判断，不将该状态单独视为失败。

若仓库 remote 仍是 HTTPS，说明 SSH 认证本身已可用；只有用户明确要求切换 remote 时，才执行：

```bash
git remote set-url origin git@<host>:<owner>/<repository>.git
git remote -v
```

## 故障处理

- `Permission denied (publickey)`：确认上传的是对应 `.pub` 文件、账号正确，并检查 `ssh-add -l`；需要时征得确认后启动 `ssh-agent` 并执行 `ssh-add <private-key-path>`。
- 存在多个密钥且连接使用了错误密钥：先用 `ssh -vT git@<host>` 确认尝试的身份文件；只有用户确认后，才为该主机添加最小化的 `~/.ssh/config` 条目。
- 组织启用了 SSO、密钥策略或 GitLab 实例使用自定义域名时，按组织要求或目标主机调整，不假定 `github.com` 或 `gitlab.com`。
