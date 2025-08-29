### 1.下载mihomo
> mimhomo官方传送门:https://github.com/MetaCubeX/mihomo/releases
<img width="1357" height="553" alt="image" src="https://github.com/user-attachments/assets/ca8a7c30-15af-4831-b1da-26a4a1b992f4" />

### 2.上传并解压
> 2.1使用scp命令将文件传输到服务器上:
`scp -P 62485 mihomo-linux-arm64-v1.19.13.gz mci@192.168.1.1:~/`
> 2.2登录服务器后，找到文件解压并重命名文件为“myproxy”

`ssh mci@192.168.1.1 -p 62485`

`gunzip mihomo-linux-arm64-v1.19.13.gz`

`mv mihomo-linux-arm64-v1.19.13 myproxy`

### 3.配置&启动

> 假设你的配置文件所在地：/home/mci/config.yaml

`myproxy -d /home/mci`
