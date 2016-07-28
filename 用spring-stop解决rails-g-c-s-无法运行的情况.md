在专案中执行rails g/c/s 之类的指令时，命令行会卡住不动且没有任何提示。

解决的办法是：

新开一个终端机窗口，进入到你的专案目录，运行spring stop，
然后会提示Sprig stopped。

这时回到之前的窗口，卡住的命令行会自动结束，然后就可以重新运行你需要的rails指令了。

update 2016-07-28:刚刚在运行bundle install的时候命令行也是卡住不动，切换sourece到taobao也没有见效，然后spring stop一下就又可以bunlde install了。