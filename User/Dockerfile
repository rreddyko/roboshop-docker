    FROM node:24.23.0 As builder
    #move the app to /app
    WORKDIR /app
    COPY package.json ./
    COPY *.js ./
    RUN npm install
   


    FROM node:24.23.0-alpine3.24 
    #move the app to /app
    WORKDIR /app
    EXPOSE 8080
    RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
        chown -R roboshop:roboshop /app
    COPY --from=builder /app /app
    USER roboshop
    CMD ["node", "server.js"]
    