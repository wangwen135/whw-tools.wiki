### 基本语法
1. "#"用来标识Velocity的脚本语句，包括#set、#if 、#else、#end、#foreach、#end、#iinclude、#parse、#macro等
2. "$"用来标识一个对象(或理解为变量)，如：$i、$msg、$TagUtil.options(...)等
3. "{}"用来明确标识Velocity变量，如在页面中有一个$someonename，此时Velocity将把someonename作为变量名，若我们程序是想在someone这个变量的后面紧接着显示name字符，则上面的标签应该改成${someone}name
4. "!"用来强制把不存在的变量显示为空白

***
### 常用
1. 循环
```
#foreach ($col in ${table.columns})
${col.name}
#end
```
2. 大小写转换
```
${strUtil.lowerCase(${col.type})}
```
> strUtil 是内部定义的一个特殊对象

