---
title: 生成SSL自签名证书New
date: 2024-05-28T09:24:59+08:00
summary: 在Rust代码中经常可以看到在struct的上面会有#[derive(Clone, Debug)]这样的代码，本文会解释这段代码的作用及与derive宏配合使用的常见trait。
slug: generate-ssl-self-signed-certificate
draft: true
categories:
  - Linux
tags:
  - Linux
---

通过openssl生成私钥

```
openssl genrsa -out server.key 1024
```

根据私钥生成证书申请文件csr

```
openssl req -new -key server.key -out server.csr
```

这里根据命令行向导来进行信息输入：

```
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:CN    <--- 这里要输入两个字母的国家名，中国是CN
State or Province Name (full name) [Some-State]:Beijing   <--- 这里输入省份
Locality Name (eg, city) []:Beijing <--- 这里输入城市
Organization Name (eg, company) [Internet Widgits Pty Ltd]:renhl <--- 这里输入组织名
Organizational Unit Name (eg, section) []:renhl
Common Name (e.g. server FQDN or YOUR name) []:renhl.com   <--- 这里是最重要的，要输入使用这个证书的域名
Email Address []:admin@acme.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:                        <--- 这里是选填的，可以不用填
An optional company name []:                    <--- 这里是选填的，可以不用填
```


使用私钥对证书申请进行签名从而生成证书

```
openssl x509 -req -in server.csr -out server.crt -signkey server.key -days 3650
```

这样就生成了有效期为：10年的证书文件，对于自己内网服务使用足够。

