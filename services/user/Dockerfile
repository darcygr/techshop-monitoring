FROM node:18-alpine

WORKDIR /app

# Copier package.json et installer les dépendances
COPY package.json ./
RUN npm install

# Copier le serveur
COPY server.js ./

# Exposer le port dynamique depuis l'environnement
EXPOSE 8000

# Lancer le serveur
CMD ["sh", "-c", "node server.js"]

