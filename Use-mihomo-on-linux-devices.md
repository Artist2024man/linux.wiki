### 1.下载mihomo
> mimhomo官方传送门:https://github.com/MetaCubeX/mihomo/releases
<img width="1357" height="553" alt="image" src="https://github.com/user-attachments/assets/ca8a7c30-15af-4831-b1da-26a4a1b992f4" />

### 2.上传并解压
1. 使用scp命令将文件传输到服务器上: `scp -P 62485 mihomo-linux-arm64-v1.19.13.gz mci@192.168.1.1:~/`
2. 登录服务器后: `ssh mci@192.168.1.1 -p 62485`
3. 解压文件： `gunzip mihomo-linux-arm64-v1.19.13.gz`
4. 重命名： `mv mihomo-linux-arm64-v1.19.13 myproxy`
5. 给可执行权限： `chmod +x myproxy`

### 3.配置
1. 请参考：https://github.com/Artist2024man/linux/blob/main/config.yaml
2. 不建议使用socks5类型的代理，可以使用vmess、vless等其他协议，传送门：https://wiki.metacubex.one/config/proxies/vmess/

### 4.启动
1. 假设配置文件路径: /home/mci/config.yaml
2. 启动: `myproxy -d /home/mci`

**该教程仅用于个人学习研究使用。**