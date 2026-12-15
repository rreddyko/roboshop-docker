FROM nodejs 24.23.0
#move the app to /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV MONGO_URL="mongodb://mongo:27017/catalogue"
CMD ["node", "server.js"]
EXPOSE 8080
