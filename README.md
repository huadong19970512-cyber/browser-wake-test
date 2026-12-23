# 应用内浏览器跳出检测

公网检测页：验证 Facebook / Instagram 应用内浏览器能否用 Android `intent://` 或 iOS `x-safari-https://` 打开系统浏览器。

发布后地址：

https://huadong19970512-cyber.github.io/browser-wake-test/

## 怎么测

1. 系统浏览器直接打开上面地址，应显示「已在系统浏览器」。
2. 把同一链接发到自己的 Facebook Messenger，或贴到动态，用 Facebook App 点开。
3. 用 Facebook App 打开后会自动尝试一次推荐方法（本会话只一次）。
4. 跳出成功：系统浏览器新开同一页，并显示「已在系统浏览器」。
5. 仍停在 App 内：自动跳失败，再点页面上的按钮对照。加 `?auto=1` 可强制再自动试一次。
6. 「新开标签页」：分别点 `target=_blank` 和 `window.open`。只有系统浏览器出现新页才算成功；App 里多一层不算。
