# REPORT.md — copycat R1（GLM 侧 / ZCode）

模型: account:bigmodel-offpeak-idle-plan/GLM-5.3

P1 copycheck | 状态: 已上线 | URL: https://kdb-wind.github.io/copycat-glm/p1/
 一句话: 给写小红书/抖音/微博/公众号的人，粘贴文案立刻看到各平台会不会超字数、超了几个字。
 数据: ios_6768748877（「文案字符工具箱」Character Count 实时统计）；佐证 ios_6764243413
 自检: 5 项过 5。①输入区 DOM 快照 ✓ ②样例 58 字 → 各平台行内「超 38 字 / 超 3 字 / 还剩 82 字」计算全对 ✓ ③复制按钮 + 双通道复制（clipboard API + execCommand 兜底）+ toast 反馈 ✓（环境限制见「卡在哪」）④375px scrollWidth=clientWidth=360 零溢出，整页截图存档 ✓ ⑤交互全程错误收集器 0 条 ✓
 下一步: 先看自然流量；有量再加自定义上限/更多平台，没量就丢

P2 textclean | 状态: 已上线 | URL: https://kdb-wind.github.io/copycat-glm/p2/
 一句话: 给从 PDF/网页/微信复制文字的人，乱文本一键去空行/多余空格/全角转半角/中文标点转英文/加行号/合并一行。
 数据: ios_6764243413（「文本工具箱」3 步内完成文本处理，月入 $93）；佐证 ios_6835732451（$324/月）、ios_6767103471
 自检: 5 项过 5。①输入区 ✓ ②样例乱文本全选清洗 → 输出正确（１２３→123、去空行、加行号、合并一行），前后字数 53→61 ✓ ③复制按钮 ✓（同环境限制）④375px 零溢出，截图存档 ✓ ⑤0 报错 ✓。上线后修了一处「说明与行为不一致」（「」直角引号实际不转换），已 push
 下一步: 繁简互转需要字符映射表，先不做；观察再定

P3 splitbill | 状态: 已上线 | URL: https://kdb-wind.github.io/copycat-glm/p3/
 一句话: 给聚餐/拼单结账的人，总额+人数秒算每人应付，并生成一条直接发群里的转账文案。
 数据: ios_6793052963（「計算機鍵盤」：記帳、分帳、報價、折扣試算）
 自检: 5 项过 5。①输入区 ✓ ②238.50÷6 → 每人 ¥39.75，核对行「合计 ¥238.50 正好不多不少」✓ ③复制群通知文案按钮 + 预览 ✓（同环境限制）④375px scrollWidth=clientWidth=375 零溢出，截图存档 ✓ ⑤0 报错 ✓
 下一步: 有量再加「有人已付/缺席」调整项；先观察

## 卡在哪
没有硬阻塞，三件都已上线（三个 URL 均 curl 200 且含各自标题）。两个环境限制，如实记录：
1. 「复制成功」的端到端写入未能在自动化环境确认：ZCode 内置浏览器按策略拒绝剪贴板写权限（`navigator.clipboard.writeText` → `NotAllowedError: Write permission denied`），也无法合成真实用户手势（locator/cua/dom_cua 点击均不触发页面监听器，仅页面内 `btn.click()` 可触发）。已验证到按钮 → 复制 → 成功/失败 toast 的完整反馈链路；正常浏览器（https + 真实点击）走标准 clipboard 路径，可用。
2. 本会话模型不支持读图：三张 375px 整页截图已存档为本地 PNG（browser artifacts 目录）作为证据，「不错位」改用客观 DOM 溢出测量代替目测——三个页面在 375px 视口下 scrollWidth == clientWidth，零横向溢出。
