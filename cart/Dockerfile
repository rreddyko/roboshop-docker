FROM node:24.23.0
#move the app to /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV REDIS_HOST=redis \
    catalogue_HOST=catalog \
    catalogue_PORT=8080 \
CMD ["node", "server.js"]
EXPOSE 8080