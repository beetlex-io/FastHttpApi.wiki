在应用接口开发中往往要针对不同协义开发相应的代理服务，但对于Websocket和http这两种协议来说就有些不同，从实现上来看Websocket可以说是Http的升级子协议， 两者在协议处理上基本一致，具体可以在解释Body上有所不同。FastHttpApi在实现过程完全支持http协议升级成websocket协议，当制定一个基于http请求的接口时，其实已经是完全支持websocket协议；从而让使用者只编写一份代码即可同时接受两种协议处理。接下来还是以Northwind的数据来描述FastHttpApi制定相应服务开发。
### 接口制定
以下制定一个简单的订单查询接口
```
    [BeetleX.FastHttpApi.Controller]
    public class Controller 
    {
        public object GetEmployeesName()
        {
            return from e in mEmployees select new { ID = e.EmployeeID, Name = e.FirstName + " " + e.LastName };
        }
        public object GetCustomersName()
        {
            return from c in mCustomers select new { ID = c.CustomerID, Name = c.CompanyName };
        }
        public object ListOrders(int employeeid, string customerid, IHttpContext context)
        {
            return mOrders.Where(o =>
            (employeeid == 0 || o.EmployeeID == employeeid)
            &&
            (string.IsNullOrEmpty(customerid) || o.CustomerID == customerid));
        }
    }
```
以上代码定义了三个Http请求：
1. `/GetEmployeesName` 获取雇员的ID和名称列表
2. `/GetCustomersName` 获取客户的ID和名称列表
2. `/ListOrders` 查询相应雇员和客户的订单信息
