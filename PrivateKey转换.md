## Private Key转换格式教程  

ProxySU调用[SSH.NET](https://github.com/sshnet/SSH.NET)库登录远程主机，目前[SSH.NET](https://github.com/sshnet/SSH.NET)只支持以下格式的密钥：  
* RSA in OpenSSL PEM and ssh.com format  
* DSA in OpenSSL PEM and ssh.com format  
* ECDSA 256/384/521 in OpenSSL PEM format  
* ED25519 in OpenSSH key format  
见官方说明：  
https://github.com/sshnet/SSH.NET#public-key-authentication  

如果当前拥有的密钥格式不是以上几种，可以下载[puttygen](https://www.puttygen.com/)工具，将其转换成上面的格式。  
下面是如何使用[puttygen](https://www.puttygen.com/)工具的简单说明。  
先在这个页页下载：https://www.puttygen.com/download-putty  
puttygen是putty工具包的一部分。  
下载后，打开puttygen.exe，按下图中所示,操作即可完成格式转换。  
![](https://github.com/proxysu/Resources/raw/master/image/puttygen.png) 
