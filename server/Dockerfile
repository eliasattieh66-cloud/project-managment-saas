FROM node:24-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY src ./src

RUN mkdir -p uploads && chown node:node uploads

ENV NODE_ENV=production
EXPOSE 5000

USER node

CMD ["node", "src/server.js"]
