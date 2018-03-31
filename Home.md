# 挖矿指南

## 下载

目前只提供 64 位**命令行**挖矿工具，分别是：

- geth-darwin-amd64 Mac 平台
- geth-linux-amd64 Linux 平台
- geth-windows-4.0-amd64.exe Windows 平台

下载完成之后务必根据 sha1sum.txt 检查文件是否完整。

另外还需下载 genesis.json 文件。

下面的例子请将 * 替换成你的系统。

Mac 和 Linux 平台下载完成之后需要执行 chmod a+x geth-*-amd64。

Mac 平台请使用 Google Chrome 下载。

## 初始化

$ geth-*-amd64 init --datadir=your/data/dir genesis.json

## 挖矿

获取中心结点 IP

$ ping e.ldbc.io -c 1
PING ldbc.io (47.74.183.28): 56 data bytes
64 bytes from 47.74.183.28: icmp_seq=0 ttl=49 time=73.961 ms

--- ldbc.io ping statistics ---
1 packets transmitted, 1 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 73.961/73.961/73.961/0.000 ms


$ geth-*-amd64 --bootnodes enode://7cfefc901c01744c59d24574c6b75e94fcccd5f16568838d6b31a8aeb8e4bde01afe851d3b0faf4c325633d7e8867c6e38b1aa13a8f55162a47d29a39d639fdb@47.74.183.28:30303 --datadir ./your/data/dir --networkid 880627901129 console 2>>console.log

**请将 @ 之后的 IP 替换成 e.ldbc.io 的最新 IP**

你会看到如下输出：

Starting node for bob on port: 40302, RPC port: 8102. Console logs sent to ./bob/console.log
Welcome to the Geth JavaScript console!

instance: Geth/v1.7.3-stable/darwin-amd64/go1.9.3
coinbase: 0x8691bf25ce4a56b15c1f99c944dc948269031801
at block: 4 (Sun, 25 Feb 2018 12:34:49 CST)
 datadir: your/data/dir
 modules: admin:1.0 debug:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0

>

执行下面的命令生成一个新钱包并设置为挖矿账号：

> personal.newAccount("钱包密码")
> miner.setEtherbase(eth.accounts[0])

查看钱包余额：

> eth.getBalance(eth.coinbase)

启动挖矿：

> miner.start()

停止挖矿：

> miner.stop()