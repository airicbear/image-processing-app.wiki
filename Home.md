`/etc/systemd/system/gunicorn.service`

```
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/home/ec2-user/cis-4517-project
ExecStart=sudo /home/ec2-user/.cache/pypoetry/virtualenvs/cis-4517-project-YeWVJUM_-py3.11/bin/gunicorn --workers 3 --bind unix:/var/run/imagepro/imagepro.sock website.wsgi:application

[Install]
WantedBy=multi-user.target
```

`/etc/nginx/nginx.conf`

```
    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;

    server {
        listen 80;
        access_log /var/log/nginx/imagepro.log;
        server_name 18.220.116.252;

        location /imagepro {
                proxy_pass http://unix:/var/run/imagepro/imagepro.sock;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
```

S3 bucket policy

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPublicRead",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::image-processing-app/*"
        }
    ]
}
```