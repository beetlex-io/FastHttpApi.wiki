组件默认是使用`Newtonsoft.Json `毕竟它的功能完善，但也面对一个问题就是性能相对没这么好；而`SpanJson`则有着非常不错的性能，如果你在输出`Json`内容里需要提高更好的输出性能，可以在组件中引入`SpanJson`组件，为了方便使用组件已经构建了相关扩展`Result`.
## 引用组件


![](https://i.imgur.com/uCf53iK.jpg)

## 使用
``` csharp
        public List<Employee> Employees()
        {
            return DataHelper.Defalut.Employees;
        }
        [SpanJsonResultFilter]
        public List<Employee> EmployeesSpan()
        {
            return DataHelper.Defalut.Employees;
        }
```
使用上并不用修改方法内部代码，扩展提供一个`SpanJsonResultFilter`过虑器。可以把这个过虑器添加到控制器或方法上即可。
## 效率
针对比较大的`json`来说提升还是非常明显的，以上雇员列表对象返回的测试中提升接近`80%`


![](https://i.imgur.com/1YWm99i.jpg)

