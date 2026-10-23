# 更新日志

## v1.0 — 2026-10-23

首个版本。

- 拦截 QQ音乐「流量提醒」推广弹窗，按标题精确匹配，不影响其他对话框
- 拦截前主动触发「不再提醒」按钮回调，避免应用卡在启动页
- 三层 hook：`Dialog.show()` 前置、`Dialog.onCreate()` 后置、`Dialog.show()` 后置兜底
- 作用域限定 `com.tencent.qqmusic`
- 支持 Android 8.0+ / LSPosed
