---
name: kcenv
description: 使用本机 kcenv 管理环境变量秘钥（macOS Keychain / Linux Secret Service）。适用于用户要求读写/迁移/验证 API Key、token、shell 环境变量、fish env.fish、秘钥环 wrapper，或让 Codex/Claude/pi 等 CLI 从本机秘钥中心读取环境变量时使用。
---

# kcenv

本技能用于操作用户本机的 `kcenv` 秘钥管理方案。

`kcenv` 是一个轻量 wrapper：

- 命令路径：`~/.local/bin/kcenv`
- 秘钥命名空间 service：`kcenv`
- 索引 account：`__KCENV_KEYS__`
- fish 自动加载：`~/.config/fish/conf.d/kcenv.fish`
- macOS 后端：`security`（Keychain）
- Linux 后端：`secret-tool`（Freedesktop Secret Service，需安装 `libsecret-tools`）

## 安全原则

必须遵守：

1. **不打印明文秘钥**：输出时只显示变量名、长度、是否存在、哈希摘要；除非用户明确要求显示某个值。
2. **只操作 kcenv 命名空间**：只能通过 `kcenv` 命令或精确的属性对操作，不扫描全局秘钥库。
   - macOS：`security -s kcenv -a NAME`
   - Linux：`secret-tool lookup service kcenv account NAME`
3. **只处理明确指定的 key**：不要猜测、不要批量导入未确认的文件；导入前先列出变量名让用户确认，除非用户已明确指定范围。
4. **索引也在秘钥环中**：`__KCENV_KEYS__` 只保存变量名列表，不保存秘钥值；不要把它当作普通环境变量读写。
5. **修改前说明**：涉及写入秘钥环、删除条目、修改 shell 配置前，先说明会改哪里和为什么。
6. **验证优先**：写入后用非明文方式验证，例如比较长度、哈希、`kcenv get` 与来源值是否一致。
7. **最小权限**：不要把生产数据库、高权限 token、无关服务秘钥自动注入到 agent 进程，除非用户明确要求。

## 常用命令

```sh
kcenv set NAME
kcenv get NAME
kcenv list
kcenv delete NAME
kcenv export --fish
kcenv export --sh
```

`kcenv set NAME` 支持从 stdin 读取：

```sh
printf '%s\n' "$VALUE" | kcenv set NAME
```

## 当前 fish 集成

交互式 fish 启动时会执行：

```fish
~/.local/bin/kcenv export --fish | source
```

位置：

```text
~/.config/fish/conf.d/kcenv.fish
```

因此新开交互式 fish 后，秘钥环中 `service=kcenv`、`account=__KCENV_KEYS__` 索引列出的变量会自动注入环境。

## 导入 env.fish 的流程

当用户要求从 `env.fish` 或类似文件迁移到 `kcenv`：

1. 只读解析候选变量名，不输出值。
2. 列出候选变量名、是否符合 `[A-Za-z_][A-Za-z0-9_]*`、是否为空、是否为 multi-value。
3. 经用户确认后，逐个执行 `printf '%s\n' "$VALUE" | kcenv set NAME`。
4. 写入后逐个验证来源值与 `kcenv get NAME` 一致，但只输出变量名、长度、哈希。
5. 再修改 shell 配置，移除旧明文文件的加载逻辑。
6. 默认不要删除旧明文文件；建议保留到用户确认，或改成备份说明文件。

## 验证模板

验证某些变量是否已由交互式 fish 自动加载：

```sh
fish -i -c 'for name in NAME1 NAME2; if not set -q $name; echo MISSING $name; exit 1; end; printf "LOADED %s len=%s\n" $name (string length -- $$name); end'
```

验证 `kcenv` 管理的 key：

```sh
kcenv list
kcenv export --fish >/tmp/kcenv-export.fish
fish -n /tmp/kcenv-export.fish
```

## 排错

- 如果非交互 `fish -c` 没有加载变量，先确认 `kcenv.fish` 中是否有 `status is-interactive` 条件；这是预期行为。
- macOS：如果 Keychain 弹权限确认，让用户在弹窗中允许当前终端/agent 访问。
- macOS：如果后台任务、SSH、launchd 读取失败，考虑 Keychain 未解锁或没有 GUI 会话权限。
- Linux：如果报 `secret-tool not found`，安装 `libsecret-tools`（Arch 安装 `libsecret`）。
- Linux：如果 SSH/无头环境读取失败，考虑 Secret Service 未运行或 keyring 未解锁；KDE 用户确认 KWallet Secret Service 已启用。
- 如果 `kcenv export --fish` 失败，检查 `__KCENV_KEYS__` 索引是否包含非法变量名。

## 禁止操作

不要执行：

```sh
# macOS
security dump-keychain
security find-generic-password -g

# Linux
secret-tool search --all
```

不要全局枚举秘钥库，也不要读取 service 不是 `kcenv` 的条目；不要把 `__KCENV_KEYS__` 暴露给普通 shell 环境。
