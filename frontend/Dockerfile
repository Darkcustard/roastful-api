
FROM node:26-slim

WORKDIR /frontend

RUN apt-get update

# Cache node modules so code-only change doesnt re-trigger npm ci
COPY package*.json ./ 
RUN npm ci
COPY . .

CMD ["npm","run","dev"]




