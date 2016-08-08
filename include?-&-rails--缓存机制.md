1.
```
if current_cart.products.include?(@product)
```
2.
```
if CartItem.find_by(product_id: @product.id,cart_id: current_cart.id)
```
这两种方式都可以找到唯一确定的CartItem记录。

include?
是数组的一个方法，可以判断另一个数组是否在当前的数组中
The methods Range#include? and Range#=== say whether some value falls between the ends of a given instance:
```
(1..10) === (3..7)  # => true
(1..10) === (0..7)  # => false
(1..10) === (3..11) # => false
(1...9) === (3..9)  # => false
```
其中
current_cart.products利用的是rails的缓存机制，
而CartItem.find_by(product_id: @product.id,cart_id: current_cart.id)会被翻译成sql语句，到数据库查询。

推荐使用current_cart.products。减少数据库查询，最大化利用缓存。 

关联添加的方法都会使用缓存，记录最近一次查询结果，以备后用。缓存还会在方法之间共享。例如：

```
customer.orders                 # retrieves orders from the database
customer.orders.size            # uses the cached copy of orders
customer.orders.empty?          # uses the cached copy of orders
```
程序的其他部分会修改数据，那么应该怎么重载缓存呢？调用关联方法时传入 true 参数即可：
```
customer.orders                 # retrieves orders from the database
customer.orders.size            # uses the cached copy of orders
customer.orders(true).empty?    # discards the cached copy of orders
                                # and goes back to the database
```
注意，使用 include? 等方法检查唯一性可能导致条件竞争。不要使用 include? 确保关联的唯一性。还是以前面的文章模型为例，下面的代码会导致条件竞争，因为多个用户可能会同时执行这一操作：
```
person.posts << post unless person.posts.include?(post)
```