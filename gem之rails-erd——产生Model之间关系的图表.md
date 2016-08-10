1.安装 Graphviz：
`brew install graphviz`  

2.安装 Rails ERD,在Gemfile里面修改如下：
``` Gemfile
group :development do
  gem "rails-erd"
end
```
```
bundle install
````
3.在终端里执行
`rake erd`

会生成一个pdf文件erd.pdf，在你的项目文件夹里~

详细内容见：http://rails-erd.rubyforge.org/install.html