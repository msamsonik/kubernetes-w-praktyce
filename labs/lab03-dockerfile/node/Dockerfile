# Oficjalny obraz nginx z przypiętą wersją (nigdy :latest)
FROM node:22-alpine

WORKDIR /app

COPY package-lock.json /app
COPY package.json  /app


RUN npm ci --omit=dev 

COPY app.js /app    

USER node
EXPOSE 3000 

CMD ["node", "app.js"]  


