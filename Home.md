Welcome to the net-speeder-shadowsocks wiki!
<h1>net-speeder-shadowsocks</h1>

<h2>搬瓦工VPS主机安装net-speeder加速工具</h2>

虽然我们选择便宜搬瓦工VPS从速度和使用体验上看还是对得起付出的成本的，但是如果能通过第三方工具或者VPS主机自身的优化提速可以解决我们项目的效率问题。

net-speeder工具的原理：主要通过TCP双线发包的方式，可以解决丢包问题，不过消耗的流量是双倍。

<h4>第一步：下载文件</h4>

wget http://www.banwagong.me/tools/centos_net-speeder.sh


<h4>第二步:安装</h4>

sh centos_net-speeder.sh

<h4>第三步：运行:</h4>

nohup /usr/local/net_speeder/net_speeder venet0 "ip" >/dev/null 2>&1 &