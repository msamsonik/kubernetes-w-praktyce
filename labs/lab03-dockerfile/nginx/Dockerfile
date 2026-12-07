# Oficjalny obraz nginx z przypiętą wersją (nigdy :latest)
FROM nginx:1.30-alpine

WORKDIR /app

# Pliki statyczne naszej strony
COPY package.json package-lock.json /app/
RUN npm ci --omit=dev
COPY app.js /app/


USER node
EXPOSE 3000

CMD ["node", "app.js"]


