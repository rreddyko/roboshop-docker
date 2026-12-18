FROM node:24.23.0-alpine3.24
#move the app to /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
EXPOSE 8080

# FROM node:24.23.0
# #move the app to /app
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]
# EXPOSE 8080
