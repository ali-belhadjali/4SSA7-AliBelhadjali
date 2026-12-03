# Étape 1 : compiler l'application Angular
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --no-audit --no-fund
COPY . .
# Le code appelle http://localhost:8080 (déjà pris par Jenkins dans la VM) :
# on remplace par /api, que nginx redirige vers le conteneur backend.
RUN sed -i 's#http://localhost:8080#/api#g' src/app/services/*.ts && npm run build

# Étape 2 : servir les fichiers compilés avec nginx (image légère)
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
