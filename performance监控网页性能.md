参考文档
- [前端性能的几个基础指标](https://segmentfault.com/a/1190000005784687)
- [外链 CSS 延迟 DOM 解析和 DOMContentLoaded](https://harttle.land/2016/05/15/stylesheet-delay-domcontentloaded.html)
- [前端性能监控：window.performance](https://juejin.im/post/59eb01e45188250988738938)
- [TAT.felix初探 performance – 监控网页与程序性能](http://www.alloyteam.com/2015/09/explore-performance/)
- [Window.performance](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/performance)


PS:
- react 的 `componentDidMount`时，`document.readyState = 'complete' || 'interactive'`【经试验，我的项目interactive居多】
- 事实上，在`document.readyState = 'interactive'`时候，MDN【如下链接】叫做交互，是用户可交互的时间节点:文档已经完成加载，文档已被解析，但是诸如图像，样式表和框架之类的子资源仍在加载；此时间节点又对应着 `performance.timing.domInteractive`
- [当初始的 HTML 文档被完全加载和解析完成之后，DOMContentLoaded 事件被触发](https://developer.mozilla.org/zh-CN/docs/Web/Events/DOMContentLoaded)
由此可见，理论上 `performance.timing.domInteractive === performance.timing.domContentLoadedEventStart`
- [Document.readyState](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/readyState)
- [window.onload和window.document.readystate的探究](https://www.cnblogs.com/Andres/p/6255906.html)

项目中的实现方法：
- 核心逻辑：获取`performance.timing` 并运算出需要的性能指标数据；
- 给`someComponent.prototype.componentDidMount` 添加发送日志方法，将上一步的运算数据上报【此处应了解下[高阶组件](https://react.docschina.org/docs/higher-order-components.html)】

`performance.timing`各时间点的取值
- 开始时间 `navigationStart`好理解
- 白屏end时间节点取： `domContentLoadedEventEnd`
- 总加载时间： `componentDidMount的时间` - `navigationStart`

额。。。白屏时间与总加载时间相差无几