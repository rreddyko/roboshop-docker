    FROM node:24.23.0
    #move the app to /app
    WORKDIR /app
    COPY package.json ./
    COPY *.js ./
    RUN npm install
    ENV MONGO_URL="mongodb://mongodb:27017/users" \
        REDIS_URL="redis://redis:6379"
    CMD ["node", "server.js"]
    EXPOSE 8080