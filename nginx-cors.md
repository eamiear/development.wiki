```nginx
location /ccs {
  root html;
  index index.html index.htm;
  add_header Access-Control-Allow-Origin *;
}
```