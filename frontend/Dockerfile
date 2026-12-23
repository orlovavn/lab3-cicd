FROM nginx:1.27-alpine

# Копируем HTML-страницу
COPY frontend/index.html /usr/share/nginx/html/index.html

# Копируем конфигурацию Nginx
COPY nginx/default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]