参考[这里](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Preloading_content)

何时用：希望资源在页面渲染完就被立即使用

作用：可以让资源更早的获取，且不易阻塞页面渲染

怎么用：``<link rel="preload" href="main.js" as="script">``

何时有作用：在浏览器主渲染机制前开始介入预渲染


