前段时间，我把 ReactJS 用 Scala 重新写了一个。代码量从近三万行降到了一千多行。

用这个框架实现的 [TodoMVC](http://thoughtworksinc.github.io/todo) 应用，只用了149行代码。
而 ReactJS 实现相同功能的 TodoMVC ，需要 488 行代码。

![Binding.scala · TodoMVC](todomvc.png)

两个多月前，我在 Scala.js 的论坛发布了这个框架。

Tim Nieradzik 是当时 Scala.js 社区最流行的响应式前端编程框架 [Widok](https://github.com/widok/widok) 的作者。他在看到这个框架后，称赞这个框架是 Scala.js 社区最有前途的 HTML 5 渲染框架，发邮件让我教他解决他最头疼的响应式变量的生命周期管理问题。
虽然我教了他，但两个月后，这个框架还是超过了他的 Widok ，成为 Scala.js 社区最流行的响应式前端编程框架。

这个框架就是[Binding.scala](https://github.com/ThoughtWorksInc/Binding.scala)。

Binding.scala 概念精简、功能强大。以下是 Binding.scala 和 Widok、ReactJS （当前最流行的 JavaScript 响应式编程框架之一）的功能对比：

<table>
  <thead>
    <tr>
      <th></th>
      <th>Binding.scala</th>
      <th>Widok</th>
      <th>ReactJS</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>是否支持 HTML 或 XHTML 语法</th>
      <td>支持</td>
      <td>不支持</td>
      <td>部分支持。正常的 HTML 无法编译。开发者必须手动把 <code>class</code> 和 <code>for</code> 属性替换成 <code>className</code> 和 <code>htmlFor</code>，还要把内联的 <code>style</code> 样式从 CSS 语法改成 JSON 语法。</td>
    </tr>
    <tr>
      <th>DOM 渲染算法</th>
      <td>精确的数据绑定</td>
      <td>精确的数据绑定</td>
      <td>虚拟 DOM 差量算法。需要额外的计算量，比 Binding.scala 慢。需要开发者手动设置 <code>key</code> 属性，不然复杂的页面会错乱。</td>
    </tr>
    <tr>
      <th>响应式的绑定表达式的生命周期管理算法</th>
      <td>随意创建、自动管理</td>
      <td>必须要开发者手动销毁</td>
      <td>不支持任意创建绑定表达式，只能创建在 <code>render</code> 函数中，所以回避了绑定表达式的生命周期管理问题</td>
    </tr>
    <tr>
      <th>是否支持静态类型检查</th>
      <td>支持，就连 HTML 写错了都能查出来</td>
      <td>支持</td>
      <td>不支持</td>
    </tr>
    <tr>
      <th>学习曲线</th>
      <td>20分钟学完所有 API ，对没用过 Scala 的人来说也很好懂（前端女神司晓静可以作证）</td>
      <td>对新手来说 DOM 语法不自然，对老手来说坑太多。</td>
      <td>上手快。但功能太弱，需要额外学习 react-router 等第三方库。状态管理很难用，Redux 等第三方库过于复杂，需要很多实战经验才能理解。</td>
    </tr>
    <tr>
      <th>如何与服务器通讯</th>
      <td>支持把 Promise 或 Future 直接当成普通的绑定变量来用。无需开发者编写任何异步代码。</td>
      <td>不支持，需要第三方库</td>
      <td>不支持，需要第三方库</td>
    </tr>
    <tr>
      <th>如何分派网址或者锚点链接</th>
      <td>支持把网址当成普通的绑定变量来用，无需第三方库。</td>
      <td>不支持</td>
      <td>不支持，需要第三方库 react-router</td>
    </tr>
    <tr>
      <th>有没有详细的 API 文档</th>
      <td>有</td>
      <td>没有</td>
      <td>有</td>
    </tr>
    <tr>
      <th>有没有中文文档</th>
      <td>你现在正在看的就是</td>
      <td>没有</td>
      <td>有</td>
    </tr>
    <tr>
      <th>有没有 fancy 的框架主页</th>
      <td>没有</td>
      <td>有</td>
      <td>有</td>
    </tr>
  </tbody>
</table>

从这个表格我们可以看出，Binding.scala 的主要缺点是没有 fancy 的主页，其他方面都比 Widok 和 ReactJS 强一点点。

Widok 或 ReactJS 本身只是 View 层框架，必须要第三方库的帮助才能完成前端开发的常用用例。但 Binding.scala 虽然概念极简，但却可以覆盖前端开发的绝大部分需求。

这个系列的博客会一共分为七篇，其中，我将用两篇博客讲解 Binding.scala 的全部 API。剩下五篇用来介绍隐藏在 Binding.scala 极简概念背后的独到设计之谜。

## 基本用法

### 第零步：构建脚本配置

首先，你需要设置项目的构建脚本。Binding.scala 就是普通的 Scala.js 库，按普通的 Scala.js 项目配置方式即可。具体参考 [Scala.js 的教程](http://www.scala-js.org/tutorial/basic/)或者[TodoMVC的源码仓库](https://github.com/ThoughtWorksInc/todo/)。

### 第一步：添加 Binding.scala 的依赖

修改你的 `build.sbt` 文件，加入以下两行

``` sbt
libraryDependencies += "com.thoughtworks.binding" %%% "dom" % "latest.release"

addCompilerPlugin("org.scalamacros" % "paradise" % "2.1.0" cross CrossVersion.full)
```

### 第二步：定义 HTML 模板

``` scala
@dom
def spinner(i: Var[Int]) = {
  <div>
    <button onclick={ event: Event => i := i.get - 1 }>-</button>
    { i.each.toString }
    <button onclick={ event: Event => i := i.get + 1 }>+</button>
  </div>
}

@dom
def render = {
  val i = Var(0)
  <div>
    { spinner(i).each }
    控件当前值是：{ i.each.toString }
  </div>
}
```

你可以在[Binding.scala的DEMO网站](https://thoughtworksinc.github.io/Binding.scala/#0)查看上述代码的运行效果

Scala 代码的语法和 ECMAScript 6 很接近。有 JavaScript 经验的同学只要参考
[From ES6 to Scala](https://www.scala-js.org/doc/sjs-for-js/es6-to-scala-part1.html) 就可以迁移到 Scala.js 了。

以上 Scala 代码创建了两个 HTML 模板，其中 `spinner` 是个数字选择组件，`render` 是页面的内容。Binding.scala 支持 Scala 代码和 HTML 模板混合编写，所以 `onclick={...}` 把一个 Scala 函数设置给了 HTML 属性 `onclick` 。

上述代码用到了 Binding.scala 的几个API：

* `@dom` 把方法标记成绑定表达式，在这个方法内可以编写 HTML 模板、可以使用 `.each` 监听其他 HTML 模板或变量。
* `Binding` 是绑定表达式。上面代码的 `spinner(i)`、`render` 和 `i` 都是 `Binding` 。
  * `Binding.each` 用来监听绑定表达式。

    `xxx.each`的含义是“each time xxx changes”。比如 `@dom def j = i.each + 5` 表示每当 `i` 改变时，`j`也改变，`j`的值是 `i` 的值加5。

    注意：`each`表示绑定表达式之间的依赖关系，所以只能写在绑定表达式的内部。`each`不是普通的函数！
* `Var` 是可以被监听的变量，`Var`继承了`Binding`。上面代码中的 `i` 就是个 `Var`。
  * `Var.each` 继承自 `Binding.each`，表示要监听变量的值。
  * `Var.get` 获取变量的当前值，不能写在绑定表达式中。
  * `:=` 对变量的赋值，并重新计算所有依赖该变量的绑定表达式，不能写在绑定表达式中。

注意：`{ event: Event => i := i.get + 1 }`没加 `@dom` ，是个普通的函数而不是绑定表达式，所以其中可以使用 `get` 和 `:=` 。

这两个 HTML 模板之间传递了绑定变量 `i` 作为参数。所以，当 `spinner` 内的 `onclick` 修改 `i` 时，`spinner` 和 `render` 中的 `i.each` 都会触发，实现了类似双向绑定的效果。

### 第三步：渲染 HTML

编写完功能后，你需要在 `main` 中把 `render` 渲染出来。

```
@JsExport def main() = {
  dom.render(document.body, render)
}
```

 * `dom.render` 接受两个参数，第一个参数表示要把模板渲染到哪个位置，第二个参数是将要渲染的模板。

最后在静态 HTML 中调用 `main()` 方法：

```
<script type="text/javascript"> SampleMain().main() </script>
```

这样一来整个程序就写完了。

到目前为止，你已经学完了 Binding.scala 的大部分 API 。下一篇博客我将介绍 Binding.scala 如何使用容器和循环。

## 相关链接

* [Binding.scala 项目主页](https://github.com/ThoughtWorksInc/Binding.scala)
* [Binding.scala • TodoMVC 项目主页](https://github.com/ThoughtWorksInc/todo)
* [Binding.scala • TodoMVC  DEMO](https://thoughtworksinc.github.io/todo)
* [Binding.scala • TodoMVC 以外的其他 DEMO](https://thoughtworksinc.github.io/Binding.scala/)
* [JavaScript 到 Scala.js 移植指南](https://www.scala-js.org/doc/sjs-for-js/es6-to-scala-part1.html)
* [Scala.js 项目主页](http://www.scala-js.org/)
* [Scala API 参考文档](www.scala-lang.org/api/current/index.html)
* [Scala.js API 参考文档](http://www.scala-js.org/api/scalajs-library/0.6.9/index.html)
* [Scala.js DOM API 参考文档](http://www.scala-js.org/api/scalajs-dom/0.8/index.html)
* [Binding.scala API参考文档](https://oss.sonatype.org/service/local/repositories/releases/archive/com/thoughtworks/binding/unidoc_2.11/4.0.1/unidoc_2.11-4.0.1-javadoc.jar/!/com/thoughtworks/binding/package.html)
* [Binding.scala 的 Gitter 聊天室](https://gitter.im/ThoughtWorksInc/Binding.scala)
