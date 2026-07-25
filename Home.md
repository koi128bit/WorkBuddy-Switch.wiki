<div align="center">
  <img
    src="https://raw.githubusercontent.com/koi128bit/WorkBuddy-Switch/main/Sources/OpenUsage/Resources/AppIcon.png"
    width="104"
    height="104"
    alt="WorkBuddy Switch 图标"
  />

  <h2>WorkBuddy Switch Wiki</h2>

  <p>
    <strong>在一个入口管理 WorkBuddy、Trae CN 与 TRAE Work。</strong>
    <br />
    账号快切、WorkBuddy 跨账号续聊，以及 Tokens、Credits 与额度视图。
  </p>

  <p>
    <a href="https://github.com/koi128bit/WorkBuddy-Switch/releases/tag/v0.2.0">
      <img
        src="https://img.shields.io/badge/下载-v0.2.0%20DMG-2ea44f?style=for-the-badge&logo=apple"
        alt="下载 v0.2.0 DMG"
      />
    </a>
  </p>
</div>

> [!NOTE]
> WorkBuddy Switch 是独立开源项目，不隶属于、未获 WorkBuddy、Trae、Kimi 或文末
> 提及的参考项目官方认可或赞助。

## 3 分钟上手

1. 从 [v0.2.0 Release](https://github.com/koi128bit/WorkBuddy-Switch/releases/tag/v0.2.0)
   下载 Universal DMG，拖入“应用程序”。
2. 在顶部选择 WorkBuddy、Trae CN 或 TRAE Work，并在对应客户端登录第一个账号。
3. 点击“保存当前账号”；换号登录后再次保存，即可从主窗口或菜单栏一键切换。

首次启动被 macOS 拦截时，请在 Finder 中右键应用并选择“打开”。完整步骤见
[安装与首次启动](安装与首次启动)。

## 你想做什么？

| 任务 | 从这里开始 |
|:---|:---|
| 保存并切换 WorkBuddy、Trae CN 或 TRAE Work 账号 | [账号保存与快速切换](账号保存与快速切换) |
| 把 WorkBuddy 旧对话放到当前账号继续 | [恢复与跨账号继续对话](恢复与跨账号继续对话) |
| 查看今天或自定义日期的 Tokens、Credits 与额度 | [Tokens、Credits 与额度](Tokens、Credits%20与额度) |
| 了解 Trae 用量来源与账号隔离方式 | [Tokens、Credits 与额度](Tokens、Credits%20与额度#trae-token-与额度如何统计) |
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

## 三个平台的支持范围

| 功能 | WorkBuddy | Trae CN | TRAE Work |
|:---|:---:|:---:|:---:|
| 保存并快速切换账号 | 支持 | 支持 | 支持 |
| Tokens / Credits / 额度 | 本地记录 + 官方额度 | 官方 API | 官方 API |
| 今天、7 天、30 天、自定义日期 | 支持 | 支持 | 支持 |
| 浏览、恢复与跨账号继续对话 | 支持 | 不支持 | 不支持 |

Trae CN 与 TRAE Work 使用独立的数据目录和 Keychain 命名空间，账号快照不能跨版本
混用。Trae 暂不读取、迁移或恢复对话。

## 三项核心能力

### 三客户端账号快切

账号快照保存在 macOS Keychain。选择提供方后，应用只操作对应客户端的登录状态；
离开当前账号前会保存最新快照，切换失败时尝试恢复原状态。

### WorkBuddy 在当前账号续聊

当前登录账号始终是目标账号。跨账号继续时只转移选中的会话，不会切回会话原账号，
也不会批量修改其他会话。迁移前会创建一致性 SQLite 备份。

### 用量与额度

默认展示今天，可切换 7 天、30 天、全部或自定义日历区间。支持账号与模型筛选、
输入/输出/缓存 Token、请求数与 Credits。WorkBuddy 用量来自本地日志并与服务端周期额度
分开呈现；Trae 用量与额度来自对应官方 API。

## 安全基线

| 数据 | 处理方式 |
|:---|:---|
| 账号凭据 | 三个客户端的快照均保存在本机 macOS Keychain，不显示、不写日志 |
| WorkBuddy 对话与用量 | 读取本机 `~/.workbuddy`；不会上传对话内容 |
| WorkBuddy 会话迁移 | 仅修改所选会话；写入前 checkpoint 并创建完整数据库备份 |
| Trae 本地数据 | 只替换认证相关字段，保留设置、插件/扩展、工作区、对话和机器标识 |
| 网络请求 | WorkBuddy 访问官方额度接口；Trae 只向官方 HTTPS 主机请求用量与额度 |

更多细节见 [数据、备份与隐私](数据、备份与隐私) 和
[安全策略](https://github.com/koi128bit/WorkBuddy-Switch/blob/main/SECURITY.md)。

## 获取帮助

- 使用问题或功能建议：[GitHub Issues](https://github.com/koi128bit/WorkBuddy-Switch/issues)
- 版本变化：[CHANGELOG](https://github.com/koi128bit/WorkBuddy-Switch/blob/main/CHANGELOG.md)
- 安全漏洞：[安全报告说明](https://github.com/koi128bit/WorkBuddy-Switch/blob/main/SECURITY.md)
- 源代码：[koi128bit/WorkBuddy-Switch](https://github.com/koi128bit/WorkBuddy-Switch)
