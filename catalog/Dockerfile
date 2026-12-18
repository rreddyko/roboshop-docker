FROM node:24.23.0-alpine3.24 As builder
#move the app to /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
#create node_modules folder and install dependencies
RUN npm install


FROM node:24.23.0-alpine3.24 
WORKDIR /app
COPY --from=builder /app /app
EXPOSE 8080
CMD ["node", "server.js"]

# FROM node:24.23.0
# #move the app to /app
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]
# EXPOSE 8080
