示例代码：https://gist.github.com/shaojunda/f14a080f055f4190663ebecdb1d52af9

1. 问号  
方法名后面加问号是 Ruby 的编码风格规范，用来表示该方法会返回一个 boolean 类型的值，但是并不会强制该方法一定要返回 boolean 值。  
参考：[question mark](http://stackoverflow.com/questions/1345843/what-does-the-question-mark-operator-mean-in-ruby)

1. 感叹号  
方法名后面加感叹号是 Ruby 的编码风格规范，用来表示该方法会去修改对象本身，Ruby 会把带有感叹号的方法称为危险的方法，因为程序中可能有其他地方会引用这个对象。但是并不会强制该方法一定要修改对象本身。  
参考：[exclamationMark](http://stackoverflow.com/questions/612189/why-are-exclamation-marks-used-in-ruby-methods)