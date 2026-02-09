FROM node:18-alpine

WORKDIR /app

COPY package.json ./
RUN npm install

COPY server.js ./
COPY db.js ./

EXPOSE 3001

CMD ["npm", "start"]
