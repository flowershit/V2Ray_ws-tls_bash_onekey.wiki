首先你需要在 cloudflare 开启 SSL（Full/Full(Strict)）
使用编辑器 打开文件 /etc/nginx/conf/conf.d/v2ray.conf（也可以备份一份到root文件夹 改错了或者是需要恢复的时候复制回来 cp /etc/nginx/conf/conf.d/v2ray.conf /root）
删除以下内容
    server {
        listen 80;
        server_name xxx;
        return 301 xxx;
    }
保存 并重启nginx systemctl restart nginx

查看nginx状态 看看是否启动成功 systemctl status nginx 如果启动成功说明配置修改无误，否则请自行排错

这时就应该可以配合 cloudflare 嵌套使用了
