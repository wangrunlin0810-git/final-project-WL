FROM nginx:alpine

# 复制网站文件
COPY index.html /usr/share/nginx/html/
COPY style.css /usr/share/nginx/html/
COPY image/ /usr/share/nginx/html/image/

# 确保图片权限
RUN chmod -R 755 /usr/share/nginx/html/image

EXPOSE 80