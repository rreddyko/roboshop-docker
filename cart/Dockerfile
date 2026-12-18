FROM node:24.23.0-alpine3.24 As builder
#move the app to /app
WORKDIR /app
COPY package.json *.js ./
RUN npm install

FROM node:24.23.0-alpine3.24
WORKDIR /app
EXPOSE 8080 
COPY --from=builder /app /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
USER roboshop
CMD ["node", "server.js"]



# FROM node:24.23.0
# #move the app to /app
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV REDIS_HOST=redis \
#     catalogue_HOST=catalog \
#     catalogue_PORT=8080 
# CMD ["node", "server.js"]
# EXPOSE 8080