<div align="center">
  <img
    src="https://raw.githubusercontent.com/koi128bit/WorkBuddy-Switch/main/Sources/OpenUsage/Resources/AppIcon.png"
    width="104"
    height="104"
    alt="WorkBuddy Switch 图标"
  />

  <h2>WorkBuddy Switch Wiki</h2>

  <p>
    <strong>切换 WorkBuddy 账号、在当前账号继续旧对话、看清 Tokens 与 Credits。</strong>
    <br />
    这里是安装、使用、数据口径与故障排查的完整手册。
  </p>

  <p>
    <a href="https://github.com/koi128bit/WorkBuddy-Switch/releases/latest">
      <img
        src="https://img.shields.io/badge/下载-最新版%20DMG-2ea44f?style=for-the-badge&logo=apple"
        alt="下载最新版 DMG"
      />
    </a>
  </p>
</div>

> [!NOTE]
> WorkBuddy Switch 是独立开源项目，不隶属于、未获腾讯、WorkBuddy、Kimi、CC Switch
> 或 usageBar 官方认可或赞助。

## 3 分钟上手

1. 从 [最新 Release](https://github.com/koi128bit/WorkBuddy-Switch/releases/latest)
   下载 Universal DMG，拖入“应用程序”。
2. 在 WorkBuddy 登录第一个账号，打开 WorkBuddy Switch，点击“保存当前账号”。
3. 在 WorkBuddy 登录第二个账号并再次保存。之后即可从主窗口或菜单栏一键切换。

首次启动被 macOS 拦截时，请在 Finder 中右键应用并选择“打开”。完整步骤见
[安装与首次启动](安装与首次启动)。

## 你想做什么？

| 任务 | 从这里开始 |
|:---|:---|
| 保存多个账号并一键切换 | [账号保存与快速切换](账号保存与快速切换) |
| 把旧对话放到当前账号继续 | [恢复与跨账号继续对话](恢复与跨账号继续对话) |
| 查看今天或自定义日期的 Tokens | [Tokens、Credits 与额度](Tokens、Credits%20与额度) |
| 处理数据库、刷新或打开失败 | [故障排查](故障排查) |
| 理解本地文件、备份和隐私 | [数据、备份与隐私](数据、备份与隐私) |
| 理解功能行为和统计口径 | [常见问题](常见问题) |
| 确认支持版本和当前限制 | [兼容性与已知限制](兼容性与已知限制) |
| 本地构建或参与贡献 | [本地构建与贡献](本地构建与贡献) |

<p align="center">
  <img
    src="https://raw.githubusercontent.com/koi128bit/WorkBuddy-Switch/main/.github/assets/overview.jpeg"
    width="1120"
    alt="WorkBuddy Switch 概览页"
  />
</p>

## 三项核心能力

### 账号快切

账号快照保存在 macOS Keychain。切换时，应用会先保存当前登录状态，再原子替换
WorkBuddy 凭据并重启 WorkBuddy；失败时尝试恢复原状态。

### 在当前账号续聊

当前登录账号始终是目标账号。跨账号继续时只转移选中的会话，不会切回会话原账号，
也不会批量修改其他会话。迁移前会创建一致性 SQLite 备份。

### 用量与额度

默认展示今天，可切换 7 天、30 天、全部或自定义日历区间。支持账号与模型筛选、
输入/输出/缓存/思考 Token、请求数、本地 Credits，以及当前账号的服务端周期额度。

## 安全基线

| 数据 | 处理方式 |
|:---|:---|
| 账号凭据 | 保存在本机 macOS Keychain，不显示、不写日志 |
| 对话与用量 | 读取本机 `~/.workbuddy`，不会上传对话内容 |
| 会话迁移 | 仅修改所选会话；写入前 checkpoint 并创建完整数据库备份 |
| 网络请求 | 仅额度刷新访问 WorkBuddy 官方资源接口 |

更多细节见 [数据、备份与隐私](数据、备份与隐私) 和
[安全策略](https://github.com/koi128bit/WorkBuddy-Switch/blob/main/SECURITY.md)。

## 获取帮助

- 使用问题或功能建议：[GitHub Issues](https://github.com/koi128bit/WorkBuddy-Switch/issues)
- 版本变化：[CHANGELOG](https://github.com/koi128bit/WorkBuddy-Switch/blob/main/CHANGELOG.md)
- 安全漏洞：[安全报告说明](https://github.com/koi128bit/WorkBuddy-Switch/blob/main/SECURITY.md)
- 源代码：[koi128bit/WorkBuddy-Switch](https://github.com/koi128bit/WorkBuddy-Switch)
