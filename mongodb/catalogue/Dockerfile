FROM node:24.23.0
WORKDIR /app
EXPOSE 8080
COPY package.json ./
COPY *.json ./
RUN npm install
ENV MONGO_URL ="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
