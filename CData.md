保证让相同代码在XHTML 中正常运行的第二个方法，就是用一个CData 片段来包含JavaScript 代
码。在XHTML（XML）中，CData 片段是文档中的一个特殊区域，这个区域中可以包含不需要解析的
任意格式的文本内容。因此，在CData 片段中就可以使用任意字符——小于号当然也没有问题，而且不
会导致语法错误。引入CData 片段后的JavaScript 代码块如下所示：
<script type="text/javascript"><![CDATA[
function compare(a, b) {
if (a < b) {
alert("A is less than B");
} else if (a > b) {
alert("A is greater than B");
} else {
alert("A is equal to B");
}
}
]]></script>
在兼容XHTML 的浏览器中，这个方法可以解决问题。但实际上，还有不少浏览器不兼容XHTML，
因而不支持CData 片段。怎么办呢？再使用JavaScript 注释将CData 标记注释掉就可以了：
<script type="text/javascript">
//<![CDATA[
function compare(a, b) {
if (a < b) {
alert("A is less than B");
} else if (a > b) {
alert("A is greater than B");
} else {
alert("A is equal to B");
}
}
//]]>
</script>
这种格式在所有现代浏览器中都可以正常使用。虽然有几分hack 的味道，但它能通过XHTML 验
证，而且对XHTML 之前的浏览器也会平稳退化。