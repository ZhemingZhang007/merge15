合成十五级 PWA 版本

文件：
- index.html：游戏本体
- manifest.json：应用名称、图标和显示方式
- sw.js：离线缓存
- icon-192.png / icon-512.png：应用图标

部署后请通过 HTTPS 访问。iPhone/iPad 使用 Safari 的“分享”->“添加到主屏幕”；Android 使用 Chrome 的“安装应用”或“添加到主屏幕”。首次联网打开并加载完成后，之后可离线启动。游戏内上传照片，最高分使用 localStorage 保存。