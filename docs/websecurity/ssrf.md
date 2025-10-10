# Server-side request forgery (SSRF)

**SSRF 服务端请求伪造**，本文将介绍一些和此漏洞相关的例题。

>## What is SSRF?
>
>Server-side request forgery is a web security vulnerability  that allows an attacker to cause the server-side application to make  requests to an unintended location.        
>
>In a typical SSRF attack, the attacker might cause the  server to make a connection to internal-only services within the  organization's infrastructure. In other cases, they may be able to force the server to connect to arbitrary external systems. This could leak  sensitive data, such as authorization credentials.        
>
>*[link](https://portswigger.net/web-security/ssrf#what-is-ssrf)*

简单来说，就是利用服务器对于某些服务的实现需要服务器本身发起请求这一点，来以服务器的管理员级别权力发起请求，最终达到跨越权限的效果

下面开始介绍一些例题：

### 1. Basic SSRF against the local server

[链接](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

根据提示：

> To solve the lab, change the stock check URL to access the admin interface at `http://localhost/admin` and delete the user `carlos`

可以知道，存在一个`/admin`路由，访问一下看到我们需要权限

用抓包工具点击股票获取信息时，我们发现存在一个POST参数`stockApi`，里面似乎就是服务器会访问的地址，我们直接改成`localhost`来获取权限，发现可以，然后进入`/admin`路由，发现存在两个用户，其中一个就是我们的`carlos`，`delete?username=`删除，完成题目

### 2. Basic SSRF against another back-end system

[链接](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)

> 前言：
>
> In some cases, the application server is able to interact with back-end  systems that are not directly reachable by users. These systems often  have non-routable private IP addresses. The back-end systems are  normally protected by the network topology, so they often have a weaker  security posture. In many cases, internal back-end systems contain  sensitive functionality that can be accessed without authentication by  anyone who is able to interact with the systems.        

根据提示知道，这一次我们需要使用内网拓扑分配之后的ip地址来进行操作，大部分内容和第一题一致，唯一的问题就是我们需要猜测内网ip地址，根据16进制规则，我们只需要从1猜测到255即可，使用bp的intrupter设置步长为1即可，最终ip地址为`192.168.0.x`

> [!Tip]
>
> 使用intruter时使用add来添加遍历尝试的内容

### 3. SSRF with blacklist-based input filter

[链接](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter)

对于存在黑名单的SSRF情景有如下几种应对方法：

> - Use an alternative IP representation of `127.0.0.1`, such as `2130706433`, `017700000001`, or `127.1`.            
> - Register your own domain name that resolves to `127.0.0.1`. You can use `spoofed.burpcollaborator.net` for this purpose.            
> - Obfuscate blocked strings using URL encoding or case variation.            
> - Provide a URL that you control, which redirects to the  target URL. Try using different redirect codes, as well as different  protocols for the target URL. For example, switching from an `http:` to `https:` URL during the redirect has been shown to bypass some anti-SSRF filters.            

对于此题，还是直接localhost，发现被过滤，再使用127.0.0.1，发现也被过滤，使用127.1发现可以访问，再访问`/admin`发现被过滤，将a两次urlencode编码混淆最终成功（`%2561`）