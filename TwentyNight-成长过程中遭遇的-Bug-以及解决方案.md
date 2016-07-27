


2016-07-26 16:12:56
-----------------------------
Bug 描述：新增的 `attribute` 参数一直为 `nil`

最开始通过以下代码生成 model

`rails g model job title:string description:text wage_upper_bound:integer wage_lower_bound:integer`

之后用 `rails g migration add_contact_to_job` 来增加一个 `attribute`（具体增加 attributes 方法参见[教程](https://xin.ontrackapp.com/posts/70)

然后 `rails s` 运行服务器后发现新增的 `contact` 无法存入参数，`rails console` 分析显示，参数 `contact` 一直是 `nil`。

-----------------------------
Bug 原因：
增加新的参数之后，没有在 `controller` 中的 `job_params` 函数中增加它

-----------------------------
解决方案：
在 `job_params` 函数中，也就是被称为 `Strong Parameter` 的过滤架构中增加新的 `attribute` ：

`params.require(:job).permit(:title, :description, :wage_upper_bound, :wage_lower_bound)`

变成

`params.require(:job).permit(:title, :description, :wage_upper_bound, :wage_lower_bound, :contact)`