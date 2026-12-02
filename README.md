# Clock widget · 时钟小挂件

一个 [DeepSeek Harness](https://github.com/deepseek/deepseek-harness)（DSH）装饰插件：在 Web 界面消息输入框下方显示一个每秒刷新的实时时钟。

> A DeepSeek Harness (DSH) decoration plugin that shows a live clock below the message composer, updating every second.

## 收录声明

本项目授权 [DSH Plugin](https://dsh-plugin.org/) 收录本仓库，并在该站展示插件信息。

## 一句话价值

安装后，Web 界面消息输入框下方多出一个每秒刷新的实时时钟，打字、发消息时随时可见当前时间。

## 能力分类

- 一级分类：界面与体验（interface）
- 二级分类：状态栏与小组件

## 这个插件能做什么

- 在 Web 客户端（Client）的 `conversation.composer.dock` 插槽——即消息输入框下方的停靠区——注入一个时钟条目（id：`clock-widget`，order：5），与内置的 `activity`、`usage` 条目并列显示。
- 时钟每 1 秒刷新一次，显示 `HH:MM:SS`（时:分:秒）。
- 时间格式跟随浏览器当前 locale（`toLocaleTimeString`），无需任何配置。
- 纯前端展示：全部逻辑运行在 Client 侧（React 组件），Host 侧无逻辑、无设置项、不读写数据。

它**不会**做的事：

- 不支持自定义时间格式或时区（当前跟随浏览器 locale）。
- 不提供配置、命令或工具，仅作界面装饰。

## 安装

```bash
dsh plugin --profile web add github:Hunter1994/dshpluginsdemo
```

> 本插件未发布 NPM 包，以上为源码安装命令（复制到终端执行即可）。也可用下面的本地方式安装。

### 方式一：从本地目录安装

1. 克隆本仓库：

   ```bash
   git clone https://github.com/Hunter1994/dshpluginsdemo
   ```

2. 在 DSH Web GUI 中打开 **Plugins** 页面，选择 **Add plugin**，指定本地包目录 `dshpluginsdemo/clock-widget` 完成安装；或者在你的 agent 会话中直接让 DSH 执行 `plugin_manager` 的 `install_bundle`，`target` 传该目录的绝对路径。

3. 安装后插件默认启用，对所有会话生效，重启后仍保留。若列表中该行为 `disabled`，在 **Plugins** 页面手动启用即可。

### 方式二：通过本仓库的插件索引安装

本仓库根目录的 [index.json](../index.json) 是插件索引（含版本 1.0.0 的 git source 指向）。已添加该索引的 DSH 安装可直接从中安装 `@local/clock-widget`。

## 使用

无需任何操作。安装并启用后，刷新（或新开）一个会话页面，输入框下方即会出现 🕒 与实时时间；输入内容、发送消息时它持续每秒更新。禁用或卸载插件后该条目随之消失。

## 效果截图

![时钟挂件效果](docs/screenshot.png)

安装后消息输入框下方的停靠区会多出一个 🕒 时钟条目（图中高亮处），每秒刷新当前时间。

## 兼容与风险说明

- **兼容**：DeepSeek Harness **>= 0.2.3-alpha.2**（见 `package.json` 的 `engines.dsh`）；仅支持 Web 客户端（`dsh.client.platform: web`），浏览器需支持 ES Module 与 React。
- **权限**：无。纯前端展示，不请求任何外部服务、不读写文件或会话数据、无 Host 侧逻辑与配置项。
- **已知限制**：时间格式跟随浏览器 locale，暂不支持自定义时区或格式。

## 目录结构

```
clock-widget/
├── package.json        # 包清单（name: @local/clock-widget, engines.dsh）
├── cordis.patch.yml    # 装载补丁：插入 clock-widget 插件行
├── index.js            # Host 半边（空实现，无 Host 逻辑）
├── client.js           # Client 半边：React 时钟组件 + dock 槽注册
├── locale/             # zh / en 本地化标题与描述
├── icon.svg            # 插件图标
├── docs/DETAIL.md      # 插件详情页文档
├── docs/screenshot.png # 效果截图
└── LICENSE             # MIT 许可证
```

## 已验证行为

- 在 `conversation.composer.dock` 注册一个 id 为 `clock-widget`（order 5）的条目，与内置条目并列。
- 完全运行于 Client 侧，无 Host 逻辑、无配置。

## 局限

- 时间显示格式跟随浏览器 locale，暂不支持自定义。

## License

[MIT](./LICENSE)
