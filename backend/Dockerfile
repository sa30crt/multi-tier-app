FROM node:20 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules
COPY . .

RUN npm prune --production

RUN chown -R node:node /app
USER node

EXPOSE 5000

CMD ["node", "server.js"]