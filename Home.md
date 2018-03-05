sysctl -w net.ipv4.tcp_timestamps="1"
sudo sysctl -w net.ipv4.tcp_tw_reuse="1"
sudo ./configure --sbin-path=/usr/local/nginx/nginx --conf-path=/usr/local/nginx/nginx.conf --pid-path=/usr/local/nginx/nginx.pid --with-http_ssl_module --with-pcre=../pcre-4.4 --with-zlib=../zlib-1.1.3