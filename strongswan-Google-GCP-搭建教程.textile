1、安装strongswan (Linux strongSwan U5.7.1/K3.10.0-957.1.3.el7.×86_64)
yum install strongswan 

2、创建证书
strongswan pki —gen —outform pem > ca.key.pem
strongswan pki —self —in ca.key.pem —dn “C=CN, O=one, CN=one t CA” —ca —lifetime 3650 —outform pem > ca.cert.pem

strongswan pki —gen —outform pem > server.key.pem
strongswan pki —pub —in server.key.pem —outform pem > server.pub.pem
strongswan pki —pub —in server.key.pem | strongswan pki —issue —lifetime 3601 —cacert ca.cert.pem —cakey ca.key.pem —dn “C=CN, O=one, CN=one t CA” —san=“你的服务器公网ip” —flag serverAuth —flag ikeIntermediate —outform pem > server.cert.pem

3、安装证书
cp -r ca.key.pem /etc/strongswan/ipsec.d/private/
cp -r ca.cert.pem /etc/strongswan/ipsec.d/cacerts/
cp -r server.cert.pem /etc/strongswan/ipsec.d/certs/
cp -r server.pub.pem /etc/strongswan/ipsec.d/certs/
cp -r server.key.pem /etc/strongswan/ipsec.d/private/

4、配置VPN
vi /etc/strongswan/ipsec.conf
config setup 
uniqueids=never #允许多个客户端使用同一个证书

conn %default #定义连接项, 命名为 %default 所有连接都会继承它
compress = yes #是否启用压缩, yes 表示如果支持压缩会启用.
dpdaction = hold #当意外断开后尝试的操作, hold, 保持并重连直到超时.
dpddelay = 30s #意外断开后尝试重连时长
dpdtimeout = 60s #意外断开后超时时长, 只对 IKEv1 起作用
inactivity = 300s #闲置时长,超过后断开连接.
leftdns = 8.8.8.8,8.8.4.4 #指定服务端与客户端的dns, 多个用","分隔
rightdns = 8.8.8.8,8.8.4.4

conn IKEv2-BASE
leftca = “C=CN, O=one, CN=one t CA” #服务器端根证书DN名称，与 —dn 内容一致 
leftsendcert = always #是否发送服务器证书到客户端
rightsendcert = never #客户端不发送证书

conn IKEv2-EAP 
keyexchange=ikev2 #默认的密钥交换算法, ike 为自动, 优先使用 IKEv2
left=%any #服务器端标识,%any表示任意 
leftid= 你的服务器公网ip #服务器端ID标识，你的服务器公网ip 
leftsubnet=0.0.0.0/0 #服务器端虚拟ip, 0.0.0.0/0表示通配. 
leftcert = server.cert.pem #服务器端证书 
leftauth=pubkey #服务器校验方式，使用证书 
right=%any #客户端标识，%any表示任意 
rightsourceip = 10.1.0.0/16 #客户端IP地址分配范围 
rightauth=eap-mschapv2 #eap-md5#客户端校验方式#KEv2 EAP 
also=IKEv2-BASE
eap_identity = %any #指定客户端eap id
rekey = no #不自动重置密钥
fragmentation = yes #开启IKE 消息分片
auto = add #当服务启动时, 应该如何处理这个连接项. add 添加到连接表中.

修改dns 
vi /etc/strongswan/strongswan.d/charon.conf

charon {
    duplicheck_enable = no #同时连接多个设备,把冗余检查关闭.
 
    # windows 公用 dns
    dns1 = 8.8.8.8
    dns2 = 8.8.4.4
}

vi /etc/strongswan/strongswan.conf
charon {
        load_modular = yes
        duplicheck_enable = no
        compress = yes
        plugins {
                include strongswan.d/charon/*.conf
        }
        dns1 = 8.8.8.8
        nbns1 =8.8.4.4
}
include strongswan.d/*.conf


5、配置用户和密码
vi /etc/strongswan/ipsec.secrets

ipsec.secrets – strongSwan IPsec secrets file
#使用证书验证时的服务器端私钥
#格式 : RSA [ | %prompt ]
: RSA server.key.pem
#使用预设加密密钥, 越长越好
#格式 [ ] : PSK 
oneTT : PSK “oneTT”

#EAP 方式, 格式同 psk 相同 (用户名/密码 例：oneAA/oneTT)
oneAA : EAP “oneTT”

#XAUTH 方式, 只适用于 IKEv1
#格式 [ ] : XAUTH “”
oneAA : XAUTH “oneTT”

6、开启内核转发
vi /etc/sysctl.conf
net.ipv4.ip_forward = 1

7.配置防火墙
firewall-cmd —permanent —add-port=500-4500/udp
firewall-cmd —permanent —add-masquerade

调整MTU-MSS
查看：firewall-cmd --get-active 或 firewall-cmd --get-default
添加GRE，否则隧道失败：firewall-cmd --permanent --direct --add-rule ipv4 filter INPUT 0 -p gre -j ACCEPT
查看：vi /etc/firewalld/direct.xml
执行：firewall-cmd —permanent —direct —add-rule ipv4 filter FORWARD 0 -p tcp -i eth0 -j TCPMSS —syn —set-mss 1299

8.启动
systemctl enable firewalld
systemctl start firewalld
systemctl enable strongswan
systemctl start strongswan

9.打开所属平台开放服务器端口（如：阿里云/google cloud platform）
添加防火墙规则 500-4500 优先级最高

9.Android/Ios/Mac/Windows 
下载证书 ca.key.pem 文件
Android：Android strongswan 客户端导入 
IOS：以邮箱形式发送，用 Safari 浏览器登录邮箱并下载 ca.key.pem 文件 安装 并 信任，新建 vpn IKEv2连接
Mac：双击 ca.key.pem 安装 并 信任，新建vpn IKEv2连接 
Windows:暂无