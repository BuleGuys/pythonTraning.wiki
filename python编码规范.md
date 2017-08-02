###分号
不要在行尾加分号, 也不要用分号将两条命令放在同一行。
###行长度
每行不超过80个字符
以下情况除外：
<li>长的导入模块语句
<li>注释里的URL
不要使用反斜杠连接行。
Python会将 圆括号, 中括号和花括号中的行隐式的连接起来 , 你可以利用这个特点. 如果需要, 你可以在表达式外围增加一对额外的圆括号。

推荐: 

    foo_bar(self, width, height, color='black', design=None, x='foo',
             emphasis=None, highlight=0)

    if (width == 0 and height == 0 and
         color == 'red' and emphasis == 'strong')

如果一个文本字符串在一行放不下, 可以使用圆括号来实现隐式行连接:

    x = ('这是一个非常长非常长非常长非常长 '
     '非常长非常长非常长非常长非常长非常长的字符串')
