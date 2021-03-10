## Cases

* 1、HTTP

```
curl http://httpbin.org/ip -v
```

* 2、HTTPS via http/1.1

```
curl https://httpbin.org/ip -v --http1.1
```

* 3、HTTPS via h2

```
curl https://httpbin.org/ip -v
```

* 4、HTTP Proxy + HTTP

```
curl -x http://127.0.0.1:8118 http://httpbin.org/ip -v
```

* 5、HTTP Proxy + HTTPS via http/1.1

```
curl -x http://127.0.0.1:8118 https://httpbin.org/ip -v --http1.1
```

* 6、HTTP Proxy + HTTPS via h2

```
curl -x http://127.0.0.1:8118 https://httpbin.org/ip -v
```

* 7、HTTPS Proxy + HTTP

```
curl -x https://proxy.lvh.me:9118 http://httpbin.org/ip -v --proxy-insecure
```

* 8、HTTPS Proxy + HTTPS via http1.1

```
curl -x https://proxy.lvh.me:9118 https://httpbin.org/ip -v --proxy-insecure --http1.1
```

* 9、HTTPS Proxy + HTTPS via h2 

```
TODO
```

* 10、Socks5 Proxy + http

```
curl -x socks5://127.0.0.1:1088 http://httpbin.org/ip -v
```

* 11、Socks5 Proxy + HTTPS via http/1.1

```
curl -x socks5://127.0.0.1:1088 https://httpbin.org/ip -v --http1.1
```

* 12、Socks5 Proxy + HTTPS via h2

```
curl -x socks5://127.0.0.1:1088 https://httpbin.org/ip -v
```
