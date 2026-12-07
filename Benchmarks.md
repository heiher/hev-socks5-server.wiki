# Benchmarks

## Summary

### Speed

![](./res/upload-speed.png)
![](./res/download-speed.png)

### CPU usage

![](./res/upload-cpu.png)
![](./res/download-cpu.png)

### Memory usage

![](./res/upload-mem.png)
![](./res/download-mem.png)

## Hardware/Software

CPU: AMD Ryzen 9 7950X 16-Core Processor (Max 5.9GHz)

OS: Ubuntu 26.04.1 LTS (Linux 7.3.7-arch1-1)

Iperf3: 3.20

Proxychains-ng: 4.17

Date: 2026-12-07

Results: best throughput of 10 runs per test

### Socks5 client

```
strict_chain
quiet_mode
tcp_read_time_out 15000
tcp_connect_time_out 8000

[ProxyList]
socks5 192.168.1.1 1080
```

### Topology

```
Namespace host                         Namespace guest
eth0:  192.168.0.8 (dummy)
veth0: 192.168.1.1                     veth1: 192.168.1.2
socks5 server(listen on: 192.168.1.1)  proxychains(connect to: 192.168.1.1)
iperf3 server(listen on: 192.168.0.8)  iperf3 client(connect to: 192.168.0.8)
```

### MTU

eth0/veth0/veth1: 1500

### Reproduce

```bash
scripts/benchmark.sh all
```

## hev-socks5-server

Version: 2.14.0 (7cbd057)

Command:

```bash
hev-socks5-server conf/main.yml
```

```yaml
main:
  workers: 16
  port: 1080
  listen-address: '192.168.1.1'
```

### Upload

```
$ proxychains iperf3 -c 192.168.0.8
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.00  sec   132 GBytes   113 Gbits/sec    0            sender
[  5]   0.00-10.00  sec   132 GBytes   113 Gbits/sec                  receiver
CPU usage: 66%
MEM usage: 2.9M
```

```
$ proxychains iperf3 -c 192.168.0.8 -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.00  sec   421 GBytes   361 Gbits/sec    0             sender
[SUM]   0.00-10.00  sec   421 GBytes   361 Gbits/sec                  receiver
CPU usage: 413%
MEM usage: 2.9M
```

### Download

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.00  sec   176 GBytes   151 Gbits/sec    0            sender
[  5]   0.00-10.00  sec   176 GBytes   151 Gbits/sec                  receiver
CPU usage: 66%
MEM usage: 2.9M
```

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.00  sec   986 GBytes   847 Gbits/sec    0             sender
[SUM]   0.00-10.00  sec   986 GBytes   847 Gbits/sec                  receiver
CPU usage: 610%
MEM usage: 2.9M
```

## microsocks

Version: 1.0.5

Command:

```bash
microsocks -q -i 192.168.1.1 -p 1080
```

### Upload

```
$ proxychains iperf3 -c 192.168.0.8
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.00  sec  51.3 GBytes  44.0 Gbits/sec    0            sender
[  5]   0.00-10.04  sec  51.3 GBytes  43.9 Gbits/sec                  receiver
CPU usage: 65%
MEM usage: 2.2M
```

```
$ proxychains iperf3 -c 192.168.0.8 -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.00  sec   264 GBytes   227 Gbits/sec    0             sender
[SUM]   0.00-10.04  sec   264 GBytes   226 Gbits/sec                  receiver
CPU usage: 842%
MEM usage: 2.4M
```

### Download

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.04  sec  41.2 GBytes  35.3 Gbits/sec    0            sender
[  5]   0.00-10.00  sec  41.2 GBytes  35.4 Gbits/sec                  receiver
CPU usage: 69%
MEM usage: 2.2M
```

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.04  sec   268 GBytes   229 Gbits/sec    0             sender
[SUM]   0.00-10.00  sec   268 GBytes   230 Gbits/sec                  receiver
CPU usage: 671%
MEM usage: 2.4M
```

## fast-socks5

Version: 1.0.0

Command:

```bash
cargo run -r --example server -- --listen-addr 192.168.1.1:1080 no-auth
```

### Upload

```
$ proxychains iperf3 -c 192.168.0.8
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.00  sec  51.2 GBytes  43.9 Gbits/sec    0            sender
[  5]   0.00-10.04  sec  51.2 GBytes  43.8 Gbits/sec                  receiver
CPU usage: 77%
MEM usage: 4.9M
```

```
$ proxychains iperf3 -c 192.168.0.8 -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.00  sec   201 GBytes   173 Gbits/sec    0             sender
[SUM]   0.00-10.04  sec   201 GBytes   172 Gbits/sec                  receiver
CPU usage: 861%
MEM usage: 5.2M
```

### Download

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.04  sec  26.7 GBytes  22.8 Gbits/sec    0            sender
[  5]   0.00-10.00  sec  26.7 GBytes  22.9 Gbits/sec                  receiver
CPU usage: 69%
MEM usage: 4.8M
```

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.04  sec   175 GBytes   149 Gbits/sec    0             sender
[SUM]   0.00-10.00  sec   175 GBytes   150 Gbits/sec                  receiver
CPU usage: 703%
MEM usage: 5.1M
```

## dante

Version: 1.4.4

Command:

```bash
sockd -f sockd.conf
```

```conf
logoutput: stderr
internal: 192.168.1.1 port = 1080
external: 192.168.0.8
clientmethod: none
socksmethod: none
user.privileged: root
user.unprivileged: nobody

client pass {
    from: 0.0.0.0/0 to: 0.0.0.0/0
}

socks pass {
    from: 0.0.0.0/0 to: 0.0.0.0/0
}
```

### Upload

```
$ proxychains iperf3 -c 192.168.0.8
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.00  sec  34.4 GBytes  29.6 Gbits/sec    0            sender
[  5]   0.00-10.00  sec  34.4 GBytes  29.6 Gbits/sec                  receiver
CPU usage: 88%
MEM usage: 22.2M
```

```
$ proxychains iperf3 -c 192.168.0.8 -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.00  sec  51.7 GBytes  44.4 Gbits/sec    0             sender
[SUM]   0.00-10.00  sec  51.7 GBytes  44.4 Gbits/sec                  receiver
CPU usage: 82%
MEM usage: 24.0M
```

### Download

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z
- - - - - - - - - - - - - - - - - - - - - - - - -
[  5]   0.00-10.00  sec  33.8 GBytes  29.0 Gbits/sec    0            sender
[  5]   0.00-10.00  sec  33.8 GBytes  29.0 Gbits/sec                  receiver
CPU usage: 89%
MEM usage: 14.3M
```

```
$ proxychains iperf3 -c 192.168.0.8 -R -Z -P 10
- - - - - - - - - - - - - - - - - - - - - - - - -
[SUM]   0.00-10.00  sec  43.0 GBytes  36.9 Gbits/sec    0             sender
[SUM]   0.00-10.00  sec  43.0 GBytes  36.9 Gbits/sec                  receiver
CPU usage: 85%
MEM usage: 17.4M
```
