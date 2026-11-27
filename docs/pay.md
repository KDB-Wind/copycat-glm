# 收款位接入（三步；今晚未执行，不注册任何支付账号）

1. 在 Lemon Squeezy（lemonsqueezy.com）注册店铺，Products → New product 建一个产品（建议买断制，价格自定）。
2. 在产品页复制 Checkout Link（形如 `https://你的店铺.lemonsqueezy.com/buy/xxxxxx`）。
3. 打开对应产品目录（`p1/`、`p2/`、`p3/`）的 `index.html`，把脚本里的常量 `BUY_URL = ""` 填成该链接，然后 `git add -A && git commit -m "pay: 接入 checkout" && git push`。

页面逻辑：`BUY_URL` 为空时，页面底部显示「内测免费」；填了链接后显示「购买正式版」跳转 checkout。

注意：主体、税务、银行信息按 Lemon Squeezy 平台要求自行完成（需实名 KYC）；本仓库不存放任何支付账号或密钥信息。
