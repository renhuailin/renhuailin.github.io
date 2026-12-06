

# 1.  部署

## 容器部署


```yaml
services:
  vault:
    image: hashicorp/vault:latest
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: dev-only-token
      SKIP_SETCAP: true
    ports:
      - "8200:8200"
```


在容器里执行：
```
export VAULT_ADDR=http://127.0.0.1:8200
```

## Run As a Service


安装binary

```
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install vault
```


配置环境变量

```
export VAULT_CONFIG=/etc/vault.d
```

```
export VAULT_BINARY=$(which vault)
```


创建systemd service文件

```
sudo tee /lib/systemd/system/vault.service <<EOF
[Unit]
Description="HashiCorp Vault"
Documentation="https://developer.hashicorp.com/vault/docs"
ConditionFileNotEmpty="${VAULT_CONFIG}/vault.hcl"

[Service]
User=vault
Group=vault
SecureBits=keep-caps
AmbientCapabilities=CAP_IPC_LOCK
CapabilityBoundingSet=CAP_SYSLOG CAP_IPC_LOCK
NoNewPrivileges=yes
ExecStart=${VAULT_BINARY} server -config=${VAULT_CONFIG}/vault.hcl
ExecReload=/bin/kill --signal HUP
KillMode=process
KillSignal=SIGINT

[Install]
WantedBy=multi-user.target
EOF

```

修改`/lib/systemd/system/vault.service` 文件的权限。
```
sudo chmod 644 /lib/systemd/system/vault.service
```

Reload systemd daemon
```
sudo systemctl daemon-reload
```


启动Vault服务
```
sudo systemctl start vault.service
```

查看Vault服务的状态
```
systemctl status vault.service
```

### Disable TLS

```
vi /etc/vault.d/vault.hcl
```

加入 `tls_disable = true`
```
listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_disable   = true
  tls_cert_file = "/opt/vault/tls/tls.crt"
  tls_key_file  = "/opt/vault/tls/tls.key"
}
```

### Unseal
登录部署vault的服务器的 http://vault-server-ip:8200

一定要记录它的keys，要保存那个json!!!
在这个URL上就可以unseal。

## Authenticating to Vault

```
export VAULT_TOKEN=<your-token>
```
或是
```
vault login
```



# 2. Secrets engines


要注意每一种secrets engine都自己专属的path，这个有点类似于文件系统，也有点类似于对象存储。
比如说kv secrets engine的path是`secret/`。



```
$ vault secrets list
Path               Type              Accessor                   Description
----               ----              --------                   -----------
agent-registry/    agent_registry    agent-registry_be2ca081    agent registry
cubbyhole/         cubbyhole         cubbyhole_0c606b49         per-token private secret storage
identity/          identity          identity_a5091b12          identity store
secret/            kv                kv_f73af919                key/value secret storage
sys/               system            system_b2e1e8f7            system endpoints used for control, policy and debugging
```

## Transit secrets engine

The transit secrets engine handles cryptographic functions on data in-transit. Vault doesn't store the data sent to the secrets engine. It can also be viewed as "cryptography as a service" or "encryption as a service". The transit secrets engine can also sign and verify data; generate hashes and HMACs of data; and act as a source of random bytes.  

传输机密引擎处理传输中数据的加密功能。Vault 不会存储发送到这个引擎的数据，也就是不落盘。

它也可以被视为“密码学作为服务”或“加密作为服务”。交通机密引擎还可以签名和验证数据;生成数据的哈希和 HMAC;并作为随机字节的来源。

The primary use case for `transit` is to encrypt data from applications while still storing that encrypted data in some primary data store. This relieves the burden of proper encryption/decryption from application developers and pushes the burden onto the operators of Vault.  
`传输`的主要用例是加密应用数据，同时将加密数据存储在某个主要数据存储中。这减轻了应用开发者在适当加密/解密上的负担，并将责任转嫁给了 Vault 的操作员。

Key derivation is supported, which allows the same key to be used for multiple purposes by deriving a new key based on a user-supplied context value. In this mode, convergent encryption can optionally be supported, which allows the same input values to produce the same ciphertext.  
支持密钥派生，允许同一密钥通过基于用户提供的上下文值推导新密钥，用于多种用途。在此模式下，可选支持收敛加密，允许相同的输入值生成相同的密文。

Datakey generation allows processes to request a high-entropy key of a given bit length be returned to them, encrypted with the named key. Normally this will also return the key in plaintext to allow for immediate use, but this can be disabled to accommodate auditing requirements.  
数据密钥生成允许进程请求返回给定比特长度的高熵密钥，并用指定密钥加密。通常这也会以明文返回密钥以便立即使用，但为了满足审计需求，也可以禁用该功能。


### Enable the transit secrets engine

默认transit引擎是不启用的，要手动启用它。
```
vault secrets enable transit
```



### Command 


#### write 创建一个加密的key

```
vault write -f transit/keys/my-key
```



# 3. Command


## 查看当前状态：
```
vault status
```

## secrets

`secrets` 命令包含一组与 Vault 的 secrets engines互动的子密令。每一种 secrets engine 的行为各不相同。


## kv

`kv` 子命令包含一组与 Vault 的 Key/Value   secrets engine  交互的子命令（同时包含 [Version 1](https://lonegunmanb.github.io/essential-vault/6.%E6%9C%BA%E5%AF%86%E5%BC%95%E6%93%8E/7.1.KV_v1.html) 以及 [Version 2](https://lonegunmanb.github.io/essential-vault/6.%E6%9C%BA%E5%AF%86%E5%BC%95%E6%93%8E/7.2.KV_v2.html)）。


### 语法

Option flags for a given subcommand are provided after the subcommand, but before the arguments.

The path to where the secrets engine is mounted can be indicated with the `-mount` flag, such as `vault kv get -mount=secret creds`.

The deprecated path-like syntax can also be used (e.g. `vault kv get secret/creds`), but this should be avoided for KV v2, because it is not actually the full API path to the secret (secret/data/foo) and may cause confusion.

A `flag provided but not defined: -mount` error means you are using an older version of Vault before the mount flag syntax was introduced. Upgrade to at least Vault 1.11, or refer to previous versions of the docs which only use the old syntax to refer to the mount path.

### Mount flag syntax (KV)

All `kv` commands can alternatively refer to the path to the KV secrets engine using a flag-based syntax like `$ vault kv get -mount=secret password` instead of `$ vault kv get secret/password`. The mount flag syntax was created to mitigate confusion caused by the fact that for KV v2 secrets, their full path (used in policies and raw API calls) actually contains a nested `/data/` element (e.g. `secret/data/password`) which can be easily overlooked when using the above KV v1-like syntax `secret/password`. To avoid this confusion, all KV-specific docs pages will use the `-mount` flag.


### 添加新key

```
vault kv put -mount=secret  creds passcode=my-long-passcode
```


### list 列出指定位置(location)的所有key

```
vault kv list -mount=secret creds/
```


### get

```
vault kv get -mount=secret creds
```

