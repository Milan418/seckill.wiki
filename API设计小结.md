##API接口设计风格
    以下有两种常见的定义接口的风格
    风格一:RPC风格
      接口       方法      EndPoint
      登录       POST      /user/login
      退出       POST      /user/logout
      注册       POST      /user/register
      用户详情   GET       /user/queryInfo

    风格二:REST风格
      接口       方法      EndPoint
      登录       POST      /sessions
      退出       DELETE    /sessions/{session_id}
      注册       POST      /users
      用户详情   GET       /users/{user_id}
    RPC(Remote Procedure Call)即远程服务调用，抽象的是过程，面向过程的，过程以动词为核心；
    REST(Resource Representational State Transfer)抽象的是资源，面向对象的，资源以名称为核心。
    **推荐使用面向对象的REST接口设计**

    接口也需要升级版本，版本号可以添加在
     (1)URI中(e.g. http://api.com/v2.1/sessions)
     (2)请求参数中(e.g. http://api.com/sessions?version=2.1)
     (3)Header中(e.g. Accept: application/json;version=2.1)

#REST简介
    REST资源---resource
       文本，图片，服务，音频，... ...
       以上实体的位置，每一个URI代表一种资源

    REST表现层---Representational
       文本:txt,html,xml,json,二进制
       图片:jpg,png
       客户端和服务器之间，传递这种资源的表现形式通过 http协议的content-type和accept体现

    REST状态转化---State Transfer
       客户端通过HTTP动词，对服务器资源进行操作，实现“表现层状态转化”
       GET:获取资源
       POST:创建资源，不具有幂等性
       PUT:创建(更新)资源，具有幂等性
       DELETE:删除资源
       其中幂等性是指:每次HTTP请求相同的参数，相同的URI,产生的结果是相同的

##API安全设计
    1.使用HTTPS
    2.用户鉴权采用TOKEN方式
       用户登录后分配一个accessToken和一个refreshToken。accessToken用于发起请求，refreshToken用于
       更新accessToken；accessToken通常要设置有效期，用户登出后accessToken和refreshToken作废。
    3.应用鉴权
       APP层级分配AppKey和AppSecret，每次向服务端发请求时，AppKey必须带上，服务端对AppKey进行校验。
       AppSecret则安全地保存在客户端，不用于网上传输，它只用于加密一些安全级别较高的数据以及为URL生
       成签名。对URL生成签名的步骤可以如下:
         a.对所有参数名进行升序排序
         b.将排序后的参数名和值拼接成字符串，格式为key1=value1&key2=value2...
         c.将上述字符串拼接到请求URI的EndPoint,并在字符串后拼接secret=AppSecret
         d.以appSecret为密钥，对上一步结果使用加密算法加密，得到签名
       通常为了加强签名的不可预测性，也可以在参加签名的参数列表中加上时间戳，服务端收到请求后可以先检查
       时间戳离当前日期是否太久，太久就不予处理。这种做法就涉及客户端和服务端时间同步问题，即使用长连接
       不断获取服务器时间，也可能因为网络原因而存在延迟。
       也可以添加一个nonce字段，该字段为一个较长的随机数，可以由客户端自己生成，服务端只判断是否存在即可，
       也可以由服务端生成，此时客户端在发请求前要先请求nonce值，服务端请求处理完后删除nonce。
   