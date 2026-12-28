# Taiji 在 Linux 上的核心与客户端组合

2026 年 12 月 28 日查阅官方文档与项目源码，回答 [C++ 与 Rust 有哪些适合轻量 Linux 多界面客户端的组合？](https://github.com/YoukouTenhouin/Taiji/issues/3)。本次未构建或跑分。以下以 Qt 6、eframe 0.38 和 iced 0.14 为参照，链接中的 `latest` 会随项目更新。

**核心和 GUI 可以分开选。** 假如会话由独立进程持有，Rust 核心能与 C++/Qt 客户端通信。要验证的是关闭 GUI 后，CLI 能否继续跟进同一项任务，并在 GUI 重连时看到一致的结果。没有一组库能单靠语言选择保证这些行为。

## 三条可行路径

| 组合 | 可以复用的能力 | 对 Taiji 的工程成本判断 |
| --- | --- | --- |
| C++ 核心与 Qt 客户端 | 核心和 CLI 可用 [QCoreApplication](https://doc.qt.io/qt-6/qcoreapplication.html) 跑无图形界面的事件循环。Qt Core、Network、Widgets 可按目标分别链接，[CMake 示例](https://doc.qt.io/qt-6/cmake-get-started.html)展示了模块拆分。 | 可共用 C++ 协议库和构建工具。部署时检查 [Qt 平台插件和动态库](https://doc.qt.io/qt-6/linux-deployment.html)。若用 Qt Quick，还要检查 [QML 模块](https://doc.qt.io/qt-6/qt-generate-deploy-qml-app-script.html)。 |
| Rust 核心与 Rust 原生客户端 | [eframe](https://docs.rs/eframe/latest/eframe/) 可运行 egui 桌面应用。[iced](https://docs.rs/iced/latest/iced/struct.Subscription.html) 可以把异步事件流接入界面。 | 可以共享 Rust 类型和构建流程。需实测中文编辑、长记录布局和图形后端。[eframe 项目模板](https://github.com/emilk/eframe_template)也列出 Linux 需要的系统开发包。 |
| Rust 核心与独立的 C++/Qt 客户端 | 同时使用下文的 Tokio 与 Qt 本机通信接口，Qt 端沿用 Qt 编辑器和列表。 | 分别维护 Cargo 和 CMake 两套构建，检查协议版本与跨语言样例。独立进程之间无须绑定 Rust 和 Qt 对象。 |

如果要让同一进程里的 Rust 对象供 Qt 使用，[CXX-Qt](https://github.com/KDAB/cxx-qt) 能生成 QObject 子类与桥接代码。项目明确说明它没有提供完整的 QWidgets Rust 绑定。若 GUI 关闭后整个进程退出，单靠这种绑定无法让另一进程的 CLI 接手尚未结束的工具调用。

## GUI 要验证的行为

| 界面 | Wayland 与中文编辑 | 流式输出与长会话 |
| --- | --- | --- |
| Qt | [Wayland QPA 插件](https://doc.qt.io/qt-6/wayland-and-qt.html)支持原生 Wayland。Qt 区分[预编辑与上屏](https://doc.qt.io/qt-6/qinputmethodevent.html)，[Qt Quick TextEdit](https://doc.qt.io/qt-6/qml-qtquick-textedit.html) 提供文本选择和 `inputMethodComposing`，可据此避免回车选词时发出消息。 | [ListView](https://doc.qt.io/qt-6/qml-qtquick-listview.html) 按视口加载，变高条目可能使滚动条跳动，增加缓存会占更多内存。后台输出应排队回到 [GUI 线程更新模型](https://doc.qt.io/qt-6/qabstractitemmodel.html)。纯文本命令日志可用 [QPlainTextEdit](https://doc.qt.io/qt-6/qplaintextedit.html) 追加和限制块数，超限会删除最早的块，完整历史需另存。 |
| egui / eframe | [eframe 默认启用 Wayland](https://docs.rs/crate/eframe/latest/features)。[egui-winit 源码](https://docs.rs/egui-winit/latest/src/egui_winit/lib.rs.html)处理预编辑与上屏并列出 Fcitx5 双拼事件样例。[TextEdit](https://docs.rs/egui/latest/egui/widgets/text_edit/struct.TextEdit.html) 支持多行编辑与选择，默认字体需[补充中文字形](https://docs.rs/egui/latest/egui/)。 | [request_repaint](https://docs.rs/egui/latest/egui/struct.Context.html#method.request_repaint) 可由后台唤醒界面。[ScrollArea](https://docs.rs/egui/latest/egui/containers/scroll_area/struct.ScrollArea.html) 可跟随尾部，`show_rows` 接收单一行高。混有换行、代码块的变高消息要另测视口布局与高度缓存。 |
| iced | [默认启用 Wayland](https://docs.rs/crate/iced/latest/features)，[TextEditor 源码](https://docs.rs/iced_widget/latest/src/iced_widget/text_editor.rs.html)处理预编辑、上屏、选择和复制。 | [Scrollable](https://docs.rs/iced/latest/iced/widget/scrollable/struct.Scrollable.html) 可报告视口。停止向界面运行时提供某个 [Subscription](https://docs.rs/iced/latest/iced/struct.Subscription.html) 会结束对应流，需把界面取消订阅和任务取消分开。 |

[Fcitx 的 Wayland 指南](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland)列出了桌面环境、工具包版本和输入法模块之间的差异。单个编辑器支持选区。跨多个消息组件拖选、滚动后保留选区仍需单独验证。

## 核心、CLI 和 TUI 能共用什么

- **本机连接。** Qt 的 [QLocalSocket](https://doc.qt.io/qt-6/qlocalsocket.html) 在 Unix 使用本地域套接字，[Qt 源码](https://raw.githubusercontent.com/qt/qtbase/dev/src/network/socket/qlocalsocket_unix.cpp)使用 `SOCK_STREAM`。Tokio 的 [UnixListener](https://docs.rs/tokio/latest/tokio/net/struct.UnixListener.html) 可监听路径，[UnixStream](https://docs.rs/tokio/latest/tokio/net/struct.UnixStream.html) 可异步收发。双方可约定同一路径与[字节流分帧规则](https://tokio.rs/tokio/tutorial/framing)。消息标识、重连补齐、慢客户端和重复批准由 Taiji 定义。移植到 Windows 可评估 Qt 与 [Tokio 命名管道](https://docs.rs/tokio/latest/tokio/net/windows/named_pipe/)，另核对[跨系统权限差异](https://doc.qt.io/qt-6/qlocalserver.html)。
- **工具进程。** [QProcess](https://doc.qt.io/qt-6/qprocess.html) 分别通知标准输出和错误就绪，销毁管理对象会终止所管理的进程。[Tokio process](https://docs.rs/tokio/latest/tokio/process/) 支持异步管道，默认丢弃 `Child` 后子进程继续运行，可配置 `kill_on_drop`。因此要明确谁持有句柄、何时等待退出、如何中止派生进程。客户端离线不能直接等同于用户要求取消。
- **终端入口。** C++ 可用 [QCommandLineParser](https://doc.qt.io/qt-6/qcommandlineparser.html) 和 [FTXUI](https://github.com/ArthurSonzogni/FTXUI)，Rust 可用 [clap](https://docs.rs/clap/latest/clap/) 和 [Ratatui](https://ratatui.rs/)。脚本投递、CLI 订阅与未来 TUI 可以复用同一组请求和事件。这样也能独立替换终端前端。

## 建议用同一组样例试验

下列负载供比较候选方案，尚未确定首版指标。

1. 在相同 Wayland 桌面、输入法和字体下，用中文选词、撤销、切换焦点、缩放窗口。检查候选窗位置、回车误发、跨两条消息拖选复制、滚回历史时的选区稳定性。
2. 回放同一份含一万条变高消息的记录，持续追加中文和长代码块。对照空闲、跟随末尾、停留在历史三种状态，记录输入到可见更新的第 95 百分位延迟、CPU 和各进程内存。可汇总 [Linux 的 `smaps_rollup` 中的 PSS](https://docs.kernel.org/filesystems/proc.html)，让共享页面按比例计入各进程。另记图形资源和构建模式。
3. 让两个会话并行，GUI 和 CLI 观察同一条长命令。依次关闭 GUI、断开慢客户端、重新连接、显式取消，检查漏报、重复执行、最终退出状态及残留子进程。核心意外终止后的恢复语义留给单独的决策。
