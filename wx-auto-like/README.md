# wx-auto-like — 微信朋友圈自动点赞小工具

一个安卓端小工具：通过「悬浮窗 + 无障碍服务」实现朋友圈逐条自动点赞，**无需 root**。

## 功能
- 悬浮窗控制条：开始 / 停止 / 实时状态 / 可拖动
- 自动识别朋友圈页面（SnsTimeLineUI 等）
- 循环执行：滚动 → 打开帖子“赞/评论”面板 → 点击“赞” → 已赞自动跳过
- 统计点赞数量，随时可停

## 使用步骤
1. 编译安装：`./gradlew assembleDebug`（需 Android SDK 34）
2. 打开 App，按提示开启：
   - **无障碍服务**（设置 → 无障碍 → 微信朋友圈自动点赞）
   - **悬浮窗权限**（“在其他应用上层显示”）
3. 点「启动悬浮窗」→「打开微信」→ 进入朋友圈
4. 点悬浮窗上的「开始」，工具开始逐条点赞；点「停止」随时结束

## 技术原理
- [LikeAccessibilityService.java](app/src/main/java/com/example/wxautolike/LikeAccessibilityService.java)：核心。监听 `TYPE_WINDOW_STATE_CHANGED` 记录当前 Activity 判断是否在朋友圈；用 `findAccessibilityNodeInfosByText` 找“两个点”按钮（content-desc 含“赞/评论”）打开面板，再精确匹配文本“赞”点击（“取消”表示已赞则跳过）；配合 `dispatchGesture` 模拟滚动和关面板。
- [FloatWindowService.java](app/src/main/java/com/example/wxautolike/FloatWindowService.java)：`TYPE_APPLICATION_OVERLAY` 悬浮窗，通过静态实例与无障碍服务通信。
- 无障碍配置 `packageNames="com.tencent.mm"`，只监听微信。

## 兼容性提示
微信各版本控件文案/content-desc 可能变化，如失效可调整：
- `LikeAccessibilityService` 中的 `TXT_LIKE_COMMENT_BTN`、`SNS_TIMELINE` 等常量
- 建议先用「开发者选项 → 布局边界」或 uiautomatorviewer 抓取当前版本微信的控件信息

## 免责声明
仅供个人学习 Android 无障碍服务 API 使用。请勿高频滥用，可能触发微信限制；使用造成的账号风险自负。
