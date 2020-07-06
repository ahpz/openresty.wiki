# 一 安装
## 1.1 下载源码openresty
   官网http://openresty.org/cn/download.html 下载最新源码
## 1.2 下载下载pcre 和 openssl 依赖源码
  (https://ftp.pcre.org/pub/pcre/) 和 openssl(https://github.com/openssl/openssl) 最新源码 （github)
## 1.3 源码编译安装
  ./configure --with-pcre=/home/pengzhi/software/pcre-8.00 --with-openssl=/home/pengzhi/software/openssl-master
  make && make install

nginx-lua 学习官网
https://github.com/openresty/lua-nginx-module

https://moonbingbing.gitbooks.io/openresty-best-practices/content/openresty/response.html
https://moonbingbing.gitbooks.io/openresty-best-practices/content/lua/editor.html
