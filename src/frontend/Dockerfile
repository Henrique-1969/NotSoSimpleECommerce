FROM node:18-alpine3.17 AS build
WORKDIR /nsse-frontend   
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Multi Stage Build - trabalha com camadas, por isso o tamanho pequeno do container
# os comandos acima não são inseridos no output final da imagem
# o From abaixo copia para a layer abaixo e descarta os comandos acima

FROM nginxinc/nginx-unprivileged:1.26-alpine
COPY --from=build /nsse-frontend/dist /usr/share/nginx/html
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx/nginx.conf /etc/nginx/conf.d/nginx.conf
USER nginx
HEALTHCHECK CMD curl --fail http://localhost:3000/ || exit 1

EXPOSE 3000
ENTRYPOINT ["nginx", "-g", "daemon off;"]