# jQuery基础课程 学习笔记 01-选择器

标签（空格分隔）： jQuery

---

[TOC]

## 一、基础选择器

>jquery能使用CSS选择器来操作网页中的标签元素。

 1. id 选择器(使用身份证号来找人)
 2. element 选择器
 3. .class 选择器
 4. \* 选择器 `$("*")`
 5. sele1,sele2,seleN 选择器 `$("sele1,sele2,seleN")`
 6. ance desc 选择器 `$("ance desc")`
 7. parent > child 选择器 `$("parent > child")`
 8. prev + next 选择器 `$("p+label").css("background-color","red") ` “远亲不如近邻”
 9. prev ~ siblings 选择器 `$("p~label").css("border", "solid 1px red")` “全部相邻元素”

## 二、过滤选择器

>**过滤选择器**是根据某过滤规则进行元素的匹配，书写时以“：”号开头,通常用于查找集合元素中的某一位置的单个元素。

 1. :first过滤选择器 `$("li:first")`
 2. :eq(index)过滤选择器 `$("li:eq(2)").css("background-color", "#60F")`
 3. :contains(text)过滤选择器 `$("li:contains('jQuery')").css("background", "green")`
 4. :has(selector)过滤选择器 `$("li:has('label')").css("background-color", "blue")`
 5. :hidden过滤选择器 `$strHTML = $("input:hidden").val()`
 6. :visible过滤选择器 `$("li:visible").css("background-color","blue")`
 7. [attribute=value]属性选择器 `$("li[title='蔬菜']").css("background-color", "green")`
 8. [attribute!=value]属性选择器 `$("li[title!='蔬菜']").css("background-color", "green")`
 9. [attribute*=value]属性选择器：获取属性值中包含某一指定内容的全部元素
 10. :first-child子元素过滤选择器 ` $("li:first-child").css("background-color", "green");` 元素集合
 11. :last-child子元素过滤选择器 `$("li:last-child").css("background-color", "blue");`

## 三、表单选择器

 1. :input表单选择器：返回全部的表单元素，不仅包括所有`<input>`标记的表单元素，而且还包括`<textarea>`、`<select>`和`<button>`标记的表单元素，因此，它选择的表单元素是最广的。如：`$("#frmTest :input").addClass("bg_blue")`
 2. :text表单文本选择器：`:text`选择器获取单行的文本输入框元素。`$("#frmTest :text").addClass("bg_blue");`
 3. :password选择器：获取表单中全部的密码输入文本框元素。
 4. :radio单选按钮选择器：获取表单中的全部单选按钮元素。
 5. :checkbox复选框选择器：定位并获取表单中的复选框元素。
 6. :submit提交按钮选择器：获取表单中的**提交按钮**元素。
 7. :image图像域选择器：当一个`<input>`元素的“type”属性值设为`image`时，该元素就是一个图像域，使用:image选择器可以快速获取该类全部元素。如：`$("#frmTest :image").addClass("bg_red");`
 8. :button表单按钮选择器：获取且只能获取“type”属性值为“button”的`<input>`和`<button>`这两类普通按钮元素。
 9. :checked选中状态选择器：获取处于选中状态的全部元素。
 10. :selected选中状态选择器：获取`<select>`下拉列表框中全部处于选中状态的`<option>`选项元素。如：`var $txtOpt = $("#frmTest :selected").text(); $("#tip").html("选中内容为:" + $txtOpt);`

 
