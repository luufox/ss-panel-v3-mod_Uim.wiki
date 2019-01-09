本Wiki参考于@zircon所写的[安装魔改前端](https://github.com/zyl6698/ss-panel-v3-mod-with-f2fpay/wiki/%E5%AE%89%E8%A3%85%E9%AD%94%E6%94%B9%E5%89%8D%E7%AB%AF)教程

### 安装面板程序

### 配置PHP( 宝塔用户 )

宝塔用户可能会在**超过某一数量节点**的时候出现 **`Undefined offset :0 in 你的网站路径`** 这个错误，
这个问题会导致后端无法进行连接，可以按照以下方法解决

在宝塔面板中找到php，点击设置

在**禁用函数**一栏找到 `system` `proc_open` `proc_get_status` 去除它

在**性能调整**中，把 PHP 运行模式设置为 **静态**

在**配置修改**中 按 Ctrl+F 搜索 `display_errors =` 改为 Off 后保存

![img](https://i.loli.net/2018/04/06/5ac64a16dbeaf.png)

web环境配置好后

```
cd /你的网站目录  例：cd /www/wwwroot/你的网站目录  
yum update
yum install git -y
git clone -b master https://github.com/NimaQu/ss-panel-v3-mod_Uim.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard
chown -R www:www *
chmod -R 755  storage
php composer.phar install
```
### 移除防跨目录移除工具(lnmp用户)

该工具可以快速的移除防跨目录的限制

`cd lnmp1.4/tools && ./remove_open_basedir_restriction.sh`

### 开启scandir()函数(lnmp用户)

`sed -i 's/,scandir//g' /usr/local/php/etc/php.ini`

###  伪静态

```
location / {
  try_files $uri $uri/ /index.php$is_args$args;
  }
```
### 修改网站目录

```
/你的网站目录/public;
```

### 配置数据库

登陆数据库

```
mysql -u root -p                                       // 这里需要输入密码
mysql>CREATE DATABASE database_name;                   //新建数据库
mysql>use database_name;                               // 选择数据库
mysql>source /网站目录/sql/glzjin_all.sql;  // 导入.sql文件

```

### 配置 sspanel

```
cd /网站目录
cp config/.config.php.example config/.config.php
vi config/.config.php
lnmp restart
```

### 创建管理员并同步用户

```
php xcat createAdmin          //创建管理员
php xcat syncusers            //同步用户
php xcat initQQWry            //下载IP解析库
php xcat resetTraffic         //重置流量
php xcat initdownload         //下载ssr程式
```

### 设置定时任务

执行 crontab -e命令, 添加以下四条

```
30 22 * * * php /网站目录/xcat sendDiaryMail
0 0 * * * php -n /网站目录/xcat dailyjob
*/1 * * * * php /网站目录/xcat checkjob
*/1 * * * * php /网站目录/xcat syncnode
```
如果需要自动备份，可模仿以下两例，自行添加一条
```
例1：每20分钟备份1次（若间隔大于60分钟，看例2）：
*/20 * * * * php -n /网站目录/xcat backup

例2：每20小时备份1次（若间隔大于24小时，自行Google）：
0 */20 * * * php -n /网站目录/xcat backup
```
如果需要财务报表，可选添加以下三条
```
5 0 * * * php /网站目录/xcat sendFinanceMail_day
6 0 * * 0 php /网站目录/xcat sendFinanceMail_week
7 0 1 * * php /网站目录/xcat sendFinanceMail_month
```
如果需要检测被墙，添加以下一条
```
*/1 * * * * php /网站目录/xcat detectGFW
```
如果要用到radius，需要添加下面这三条
```
*/1 * * * * php /网站目录/xcat synclogin
*/1 * * * * php /网站目录/xcat syncvpn
*/1 * * * * php -n /网站目录/xcat syncnas
```
后端手动对接
软件安装
```
wget https://github.com/jedisct1/libsodium/releases/download/1.0.16/libsodium-1.0.16.tar.gz
tar xf libsodium-1.0.16.tar.gz && cd libsodium-1.0.16
./configure && make -j2 && make install
echo /usr/local/lib > /etc/ld.so.conf.d/usr_local_lib.conf
ldconfig

cd /root
apt update
apt install python-setuptools -y
easy_install pip
git clone -b manyuser https://github.com/NimaQu/shadowsocks.git
cd shadowsocks
pip install -r requirements.txt
cp apiconfig.py userapiconfig.py
cp config.json user-config.json
```
数据库对接
修改 NOTE_ID ， API_INTERFACE 为 glzjinmod， Mysql 设置
```
vi userapiconfig.py
```

检查是否对接成功
```
python server.py
```
输出以下信息表示对接成功，否则对接失败。对接失败请重新修改 userapiconfig.py


确认没问题后运行即可
```
./run.sh
```
systemctl 脚本
/usr/lib/systemd/system/ssr_node.service
/sys/fs/cgroup/systemd/system.slice/ssr_node.service
```
[Unit]
Description=Shadowsocksr Node Service
After=rc-local.service

[Service]
Type=simple
User=root
Group=root
ExecStart=/usr/bin/nohup /usr/bin/python /root/shadowsocks/server.py m>> /var/log/ssserver.log 2>&1 &
ExecStop=/usr/bin/bash /root/shadowsocks/stop.sh
Restart=always
LimitNOFILE=512000

[Install]
WantedBy=multi-user.target
```