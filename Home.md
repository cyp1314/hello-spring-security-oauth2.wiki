### ### 认证环节

![image](https://user-images.githubusercontent.com/33513409/85005623-a7ae2600-b18b-11ea-9097-4d891b465ef8.png)

1. 前端发起获取 `token` 请求。

   参数说明：

   grant_type：password  授权类型，写死password

   username:admin  账号

   password：密码

   Authorization：使用`Basic` + 授权服务器`client_id` 的值 + 授权服务器`secret` 的值进行base64加密。

   ![image](https://user-images.githubusercontent.com/33513409/85009090-74ba6100-b190-11ea-9249-43642199c483.png) 

   

   

   测试页面如下：使用html+jquery进行测试

   ```
   <!DOCTYPE html>
   <html>
   	<head>
   		<meta charset="utf-8">
   		<title></title>
   		<script src="js/jquery.js"></script>
   	</head>
   	<body>
   		<button onclick="getToken()">获取Token</button>
   		<script>
   			function getToken() {
   				$.ajax({
   					url: 'http://127.0.0.1:8301/auth/oauth/token?grant_type=password&username=admin&password=123456',
   					type: 'post',
   					dateType: 'json',
   					headers: {
   						'Content-Type': 'application/json;charset=utf8',
   						'Authorization': 'Basic YXBwOjEyMzQ1Ng=='
   					},
   					success: function(data) {
   						console.log(data);
   						document.write(JSON.stringify(data));
   					},
   					error: function(data) {
   						console.log("error");
   					}
   				});
   			}
   		</script>
   	</body>
   </html>
   ```

   ![image](https://user-images.githubusercontent.com/33513409/85008832-17261480-b190-11ea-92fd-3a6fe2947aee.png)

2. 获取到Token之后自行保留。

3. 如果Token过期，则可以使用`refresh_token` 方式刷新 `access_token`

   header 头部需要添加和获取授权一样的 `Authorization` 字段

   ![image](https://user-images.githubusercontent.com/33513409/85009868-b8619a80-b191-11ea-8e4a-fd7aa65aca84.png)

   ![image](https://user-images.githubusercontent.com/33513409/85009920-c9121080-b191-11ea-8d1c-2dc0ce1356b6.png)



### 授权环节

接口待开发中。直接访问 `http://127.0.0.1:8083/auth/user` 获取到用户数据。

![image-20200618183722949](https://user-images.githubusercontent.com/33513409/85010746-193da280-b193-11ea-982c-9e8d4b7ebce9.png)
