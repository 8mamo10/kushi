# kushi

## Server

- `e2-micro` is enough.
- Accepe HTTP traffic.
- Tag: `http-server`

## Proxy

```
$ sudo apt update
$ sudo apt install tinyproxy -y
$ sudo vi /etc/tinyproxy/tinyproxy.conf
$ sudo systemctl restart tinyproxy
```

```
Allow 127.0.0.1
Allow xxx.xxx.xxx.xxx
```

## Firewall

- allow-ssh-iap
  - For browser ssh.
  - Source IP.
  - Protocol: TCP/22
- allow-tinyproxy
  - For proxy.
  - Target tags: `http-server`
  - Source IP.
  - Protocol: TCP/xxxx
