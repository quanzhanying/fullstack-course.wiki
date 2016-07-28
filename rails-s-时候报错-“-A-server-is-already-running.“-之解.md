今天run: rails s 的时候报错如下：

=> Booting Puma
=> Rails 5.0.0 application starting in development on http://localhost:3000
=> Run `rails server -h` for more startup options
A server is already running. Check /Users/jane/job-listing/tmp/pids/server.pid.
Exiting
![](file:///Users/jane/Desktop/Screen%20Shot%202016-07-28%20at%2010.43.00%20AM.png)
解法：
1. 终端中输入 sudo lsof -iTCP -sTCP:LISTEN -P | grep :3000
2. 输入本机密码 
 
3. 终端中输入ruby后面的号码，如我是16705: kill -9 16705



