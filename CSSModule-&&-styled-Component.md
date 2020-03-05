CSSModule && styled-Component
# 一、cssModule
1、css文件里所以的类都会被编译生成新类名，无论是否被用到;

2、类的命名只需保证同一文件内不同即可；

3、善用类名继承


# 二、styled-component
[中文文档翻译](https://github.com/hengg/styled-components-docs-zh)

[官网](https://styled-components.com/)

## 1.  styled
```
styled.tagName`css`
styled(tagName/ReactComponent)`css`
// 样式对象 ``模板字符串支持所有css语法
```
```
styled.tagName/ReactComponent({})
在render外部去生成styledComponent，否则每次渲染都会重新生成styledComponent
```
有他的Ref属性，返回的是DOM节点或者React组件实例、也接收回调函数；

## 2.属性传递; 
### attrs方法
```
styled(tagName/ReactComponent)`
color: ${props => props.key ? '#999' : '#fff'};
${props => css()}`
```
如果目标元素是DOM元素。styledComponent传递props时会把已知的HTML属性传递给DOM【如果是React组件则会把所以属性传递给该组件】

<Input placeholder="请输入" />

如上styledComponent组件Input的placeholder属性会传递给input元素；

### attr添加属性 
```
styled(tagName/ReactComponent).attr({
placeholder: '请输入'
// placeholder: props => props.placeholder || '请输入...'
})
```
第一种写法的placeholder的值将一直是 请输入，引入组件传入属性将不起作用

## 3. 样式继承
styled方法
标签替换 as属性【同样可以是自定义组件,需要手动接收classname属性】
## 4.css方法 生成css代码段
.伪类、伪元素、类名嵌套
其中 & 表示当前组件
```
styled(tagName/ReactComponent)`
xxxx;
[someStyledCom] {xxx}
:hover: {xxx}
&.someClass{xxx}`
```
## 5.ThemeProvider
其后代组件的props都可以收到theme属性值
theme值可以是对象和函数；函数入参是上一个ThemeProvider的thme值
可以通过ThemeProvider
