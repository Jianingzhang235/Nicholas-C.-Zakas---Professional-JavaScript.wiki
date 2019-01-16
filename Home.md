使用<script>元素的方式有两种：直接在页面中嵌入JavaScript 代码和包含外部JavaScript
文件。
在使用<script>元素嵌入JavaScript 代码时，只须为<script>指定type 属性。然后，像下面这
样把JavaScript 代码直接放在元素内部即可：
<script type="text/javascript">
function sayHi(){
alert("Hi!");
}
</script>
包含在<script>元素内部的JavaScript 代码将被从上至下依次解释。就拿前面这个例子来说，解释
器会解释一个函数的定义，然后将该定义保存在自己的环境当中。在解释器对<script>元素内部的所
有代码求值完毕以前，页面中的其余内容都不会被浏览器加载或显示。
在使用<script>嵌入JavaScript 代码时，记住不要在代码中的任何地方出现"</script>"字符串。
例如，浏览器在加载下面所示的代码时就会产生一个错误：
<script type="text/javascript">
function sayScript(){
alert("</script>");
}
</script>
因为按照解析嵌入式代码的规则，当浏览器遇到字符串"</script>"时，就会认为那是结束的
</script>标签。而通过转义字符“/”可以解决这个问题，例如：
<script type="text/javascript">
function sayScript(){
alert("<\/script>");
}
</script>
这样写代码浏览器可以接受，因而也就不会导致错误了。