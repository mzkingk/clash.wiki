xtls-rprx-splice模式不会报错，但会被强行使用xtls-rprx-direct
配置示例
```
proxies:
  - name: xtls
    server: www.example.top
    port: 443
    type: vless
    uuid: 78ca21d1-1254-e0ae-f289-4aba111f3a5d
    cipher: auto
    network: http
    tls: true
    flow: xtls-rprx-direct
    skip-cert-verify: true
```