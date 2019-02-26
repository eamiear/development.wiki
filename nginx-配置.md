```nginx
user  www www;
worker_processes  4;

#pid		logs/nginx.pid;

worker_rlimit_nofile 5000;
events {
	worker_connections  5000;
}


http {
	include	   mime.types;
	default_type  application/octet-stream;

	#log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
	#				  '$status $body_bytes_sent "$http_referer" '
	#				  '"$http_user_agent" "$http_x_forwarded_for"';

	#access_log  logs/access.log  main;

	sendfile	on;
	tcp_nopush	on;
	keepalive_timeout  65;

	gzip  on;
	
	
	### www server configuration
	upstream www-myuto {
		server 102.108.107.74:80;
	}

     server {
        listen       80;
        server_name  crm.myuto.com;
        rewrite ^/(.*) https://$server_name$request_uri? permanent;
        #location / {
        #  proxy_pass http://102.108.107.74:80/;
       #}
}

        upstream webparking {
                server 102.108.40.231:8080;
        }

     server {
        listen       80;
        server_name  parking.my.com;
        rewrite ^/(.*) https://$server_name$request_uri? permanent;
        #location / {
        #    proxy_pass http://webparking/;
        #}
}

	server {
		listen 80;
		server_name www.my.com myuto.com www.uto.com.cn uto.com.cn mgr.myuto.com mp.myuto.com;
		if ( $host = 'mgr.myuto.com' ) {
			rewrite ^/(.*) https://mgr.myuto.com$request_uri? permanent;
		}
		if ( $host = 'mp.myutopa.com' ) {
			rewrite ^/(.*) https://mp.myuto.com$request_uri? permanent;
		}
		rewrite ^/(.*) https://$server_name$request_uri? permanent;
	}
	
	server {
		listen 443 ssl;
		server_name www.myuto.com myuto.com www.uto.com.cn uto.com.cn mgr.myuto.com mp.myuto.com crm.myuto.com;
		charset utf-8;
		
		ssl_certificate /opt/nginx/cert/214358407240688.pem;
		ssl_certificate_key /opt/nginx/cert/214358407240688.key;
		ssl_session_timeout 5m;
		ssl_protocols SSLv2 SSLv3 TLSv1;
		ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP;
		ssl_prefer_server_ciphers on;
		
		location / {
				proxy_pass http://www-myuto/;
				client_max_body_size	10m;
				proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
				proxy_redirect	 off;
				proxy_set_header   Host			 $host;
				proxy_set_header REMOTE-HOST $remote_addr;
				proxy_set_header   X-Real-IP		$remote_addr;
				proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
				proxy_max_temp_file_size 0;
				proxy_connect_timeout	  90;
				proxy_send_timeout		 90;
				proxy_read_timeout		 90;
				proxy_buffer_size		  4k;
				proxy_buffers			  4 32k;
				proxy_busy_buffers_size	64k;
				proxy_temp_file_write_size 64k;
		}
	}
	
        server {
                listen 443 ssl;
                server_name parking.myuto.com;
                charset utf-8;

                ssl_certificate /opt/nginx/cert/214358407.pem;
                ssl_certificate_key /opt/nginx/cert/214358407.key;
                ssl_session_timeout 5m;
                ssl_protocols SSLv2 SSLv3 TLSv1;
                ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP;
                ssl_prefer_server_ciphers on;

                location / {
                  proxy_pass  http://102.108.40.231:8080;
		}
}

	### api server configuration
	upstream api-myutopa {
		server 102.108.107.72:8080;	#API_1
		server 102.108.107.55:8080;	#API_2
		#check interval=3000 rise=2 fall=5 timeout=1000;
	}
	server {
		listen 80;
		
		listen 443 ssl;
		server_name api.myuto.com;
		
		#ssl https config
		ssl_certificate /opt/nginx/cert/214358407.pem;
		ssl_certificate_key /opt/nginx/cert/214358407.key;
		ssl_session_timeout 5m;
		ssl_protocols SSLv2 SSLv3 TLSv1;
		ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP;
		ssl_prefer_server_ciphers on;
		
		location / {
			proxy_pass http://api-myuto/t-api-gateway/;
			
			client_max_body_size  10m;
			proxy_set_header	  X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_redirect		off;
			proxy_set_header	  Host			 $host;
			proxy_set_header	  REMOTE-HOST $remote_addr;
			proxy_set_header	  X-Real-IP		$remote_addr;
			proxy_next_upstream   error timeout invalid_header http_500 http_502 http_503 http_504;
			proxy_max_temp_file_size 0;
			proxy_connect_timeout	  90;
			proxy_send_timeout		 90;
			proxy_read_timeout		 90;
			proxy_buffer_size		  4k;
			proxy_buffers			  4 32k;
			proxy_busy_buffers_size	64k;
			proxy_temp_file_write_size 64k;
		}
	}

upstream parkingapi {
                server 102.108.40.229:8080;
                server 102.108.40.228:8080;
        }

     server {
        listen       80;
        server_name  parkingapi.myuto.com;
        rewrite ^/(.*) https://$server_name$request_uri? permanent;
       } 
	
        server {
                listen 443 ssl;
                server_name parkingapi.myuto.com;
                charset utf-8;

                ssl_certificate /opt/nginx/cert/214358407.pem;
                ssl_certificate_key /opt/nginx/cert/214358407.key;
                ssl_session_timeout 5m;
                ssl_protocols SSLv2 SSLv3 TLSv1;
                ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP;
                ssl_prefer_server_ciphers on;

                location / {
                 proxy_pass http://parkingapi/;
}
}

}

```