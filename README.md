# 应用内浏览器跳出检测

公网检测页：验证 Facebook / Instagram 应用内浏览器能否用 Android `intent://` 或 iOS `x-safari-https://` 打开系统浏览器。

发布后地址：

https://huadong19970512-cyber.github.io/browser-wake-test/

## 怎么测

1. 系统浏览器直接打开上面地址，应显示「已在系统浏览器」。
2. 把同一链接发到自己的 Facebook Messenger，或贴到动态，用 Facebook App 点开。
3. 若显示「在应用内浏览器」，再点「打开系统浏览器」。
4. 跳出成功：系统浏览器新开同一页，并显示「已在系统浏览器」。
5. 仍停在 App 内、环境没变：该方法在这台机、这个 App 版本上无效。
