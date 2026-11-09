# NanoMQ 2883 证书链修复记录

2026-11-09，`nanomq.bosch-smartlife.com:2883` 仅发送站点证书，Go 客户端报
`x509: certificate signed by unknown authority`。证书未过期；服务器的
`cert.pem` 已包含站点证书、Let's Encrypt YR1 和 Root YR-by-X1，共三张。

旧版 OpenSSL 引擎的 `open_config_own_cert` 只读取第一张证书，未把剩余证书
加入发送链。上游问题说明：<https://github.com/nanomq/NanoNNG/pull/1643>。

## 已完成的线上修复

主机 `52.131.235.89`，容器 `crib-nanomq`。保留镜像
`crib-nanomq:0.24.13-errclear-keepalive-20260529` 及其定制补丁。
宿主文件 `/media/data/docker/nanomq/nanomq.conf` 的 SSL listener 只改一项：

```hocon
listeners.ssl {
    bind = "0.0.0.0:8883"
    keyfile = "/etc/certs/key.pem"
    certfile = "/etc/certs/cert.pem"
    cacertfile = "/etc/certs/cert.pem"
    verify_peer = false
    fail_if_no_peer_cert = false
}
```

这是旧引擎的兼容修复：OpenSSL 从证书存储补齐发送链。
`verify_peer=false` 保持不变，客户端无需提供证书。
两个配置均引用同一个完整证书文件，续期时无需维护另一份中间证书副本。

先使用相同镜像、相同证书目录和候选配置启动隔离容器，仅绑定
`127.0.0.1:28883`。验证通过后，备份线上配置并原位写入，以保持文件绑定
挂载的 inode，随后重启原容器。北京时间 22:39:54 容器启动，22:39:56
生产后端记录 `MQTT Connected tls://nanomq.bosch-smartlife.com:2883`。

备份文件：
`/media/data/docker/nanomq/nanomq.conf.bak-tls-chain-20261109_143952`
（文件名使用服务器时区）。如需回滚，应将该备份内容原位写回配置文件，
再重启 `crib-nanomq`。回滚会恢复证书缺链问题。

## 验证结果

- 隔离实例和线上端口均发送三张证书，域名校验通过。
- 本机和 Certimate 主机 `rblc-1` 的 OpenSSL 系统信任校验均返回
  `Verify return code: 0 (ok)`。
- Go 标准库使用系统根证书、`skip_verify=false`，收到三张证书并成功构建信任链。
- 使用后端账号，MQTT 登录、订阅、发布后接收同一诊断消息、PING/PINGRESP
  均通过；测试使用唯一客户端 ID、唯一主题、非 retained 消息和 clean session。
- 临时容器及测试配置已清理。未修改客户端校验开关、证书、私钥或镜像。

可复核：

```sh
openssl s_client -connect nanomq.bosch-smartlife.com:2883 \
  -servername nanomq.bosch-smartlife.com \
  -verify_hostname nanomq.bosch-smartlife.com \
  -showcerts -verify_return_error </dev/null
```

## 本地源码修复与回归

`nng/src/supplemental/tls/openssl/openssl.c` 现在清除旧发送链并逐张加载
PEM 中的后续证书，通过 `SSL_CTX_add_extra_chain_cert` 加入发送链；
允许尾部空白，拒绝损坏、截断或非证书的尾部内容。此补丁尚未部署到线上镜像。

OpenSSL TLS 库目标 `nng` 编译通过。回归脚本生成临时 CA、中间证书和站点证书，
通过真实 TLS 握手验证完整链、尾部空白、缺链失败、替换配置清除旧链，以及三种
损坏尾部拒绝，全部通过：

```sh
cmake -S . -B /tmp/nanomq-tls-chain-build \
  -DNNG_ENABLE_TLS=ON -DNNG_TLS_ENGINE=open \
  -DCMAKE_BUILD_TYPE=Release -DNNG_TESTS=OFF -DNNG_TOOLS=OFF \
  -DBUILD_NANOMQ_CLI=OFF -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build /tmp/nanomq-tls-chain-build --target nng -j 8
python3 nng/tests/tls_chain_regression.py /tmp/nanomq-tls-chain-build/nng/libnng.a
```

完整 Broker 构建仍受现有主仓库和 NNG 子模块接口不匹配影响：
`nanomq/bridge.c` 引用了 `conf_bridge_node.connected`，当前子模块未定义该字段。
没有为解决证书问题改动这部分业务代码。未来构建并部署源码补丁前，需要先处理
该版本匹配问题；线上配置修复已独立完成并验收。
