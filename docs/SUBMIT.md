# 插件提交 Issue 模板（复制到 https://github.com/dshplugin/dsh-plugin-hub/issues/new 提交）

标题格式：

```
[插件提交] Hunter1994/clock-widget — 在消息输入框下方显示每秒刷新的实时时钟
```

正文：

```markdown
### 仓库地址
https://github.com/Hunter1994/clock-widget

### 收录声明（必须）
在 README 中加入下面这一行，链接指向 https://dsh-plugin.org/；缺少这一行的仓库不会被收录：
本项目授权 [DSH Plugin](https://dsh-plugin.org/) 收录本仓库，并在该站展示插件信息。

### 一句话价值
安装后在 Web 界面消息输入框下方显示一个每秒刷新的实时时钟，打字、发消息时随时可见当前时间。

### 能力分类
界面与体验

### 二级分类
状态栏与小组件

### 安装命令
dsh plugin --profile web add github:Hunter1994/clock-widget

### 兼容与运行要求
DeepSeek Harness >= 0.2.3-alpha.2（engines.dsh）；仅 Web 客户端（dsh.client.platform: web）

### 许可证
MIT

### 截图 / 演示
![时钟挂件效果](https://raw.githubusercontent.com/Hunter1994/clock-widget/main/docs/screenshot.png)
安装后消息输入框下方出现 🕒 与实时时间（每秒刷新）。

### 补充说明
纯前端展示，无 Host 逻辑、无配置项、不请求外部服务、不读写文件或会话数据。时间格式跟随浏览器 locale，暂不支持自定义。

### 提交前自查
- [x] README 已加入收录声明：本项目授权 [DSH Plugin](https://dsh-plugin.org/) 收录本仓库，并在该站展示插件信息。
- [x] 仓库已公开
- [x] 已添加 GitHub topic：dsh-plugin
- [x] README 包含安装命令
- [x] 插件导出 apply(ctx) 模块
- [x] 仓库根目录包含 package.json
- [x] package.json 的 repository 字段与 owner/repo 一致（https://github.com/Hunter1994/clock-widget）
- [x] engines.dsh 已声明（^0.2.3-alpha.2）
- [ ] 安装命令已在隔离/本地环境验证（可选加分项：安装 → 注册 → 卸载全流程）
```

## 收录后还需在 GitHub 上确认的操作

1. 仓库为公开仓库；
2. 仓库 Topics 添加 `dsh-plugin`（GitHub 仓库页右侧 ⚙️ Topics 处添加）；
3. 若想出现在 DSH 插件中心（商城），需把包发布到 npm，安装命令改为 `dsh plugin --profile web add <包名>`；当前为源码安装，本站照常收录但不出现在插件中心。
