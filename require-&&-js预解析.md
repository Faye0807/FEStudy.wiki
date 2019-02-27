### 问题：
> 在一个服务端渲染的项目中，前端组件import js文件时，还没调用该文件内的方法，就开始报错
>【当时是一个window is not define，因为在服务端渲染时，window等变量是没有的】

先给出答案：
根本原因：js的预解析 && js变量提升问题
- [详解js运行机制（1）-- 预解析](https://www.cnblogs.com/ldq678/p/9758757.html)
- [浅谈javascript解析引擎解析过程](https://blog.csdn.net/lq15310444798/article/details/77574320)
网上相关资源很多，简单摘抄两个；

另外一个原因
- import：编译时引入
- require：运行时引入
所以，import编译引入时候，在服务端window就爆出 not define的错了；

### 解决方法：
- 判断在客户端环境时候动态 require 想要的文件

赶脚这个方法不是很优雅😔