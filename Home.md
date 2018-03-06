sysctl -w net.ipv4.tcp_timestamps="1"
sudo sysctl -w net.ipv4.tcp_tw_reuse="1"
sudo ./configure --sbin-path=/usr/local/nginx/nginx --conf-path=/usr/local/nginx/nginx.conf --pid-path=/usr/local/nginx/nginx.pid --with-http_ssl_module --with-http_v2_module --with-pcre=pcre-8.38 --with-zlib=zlib-1.2.11 --add-module=ngx_brotli --add-module=incubator-pagespeed-ngx-1.13.35.2-stable

sudo apt-get install libuuid1=2.20.1-5.1ubuntu20
sudo apt-get install uuid-dev