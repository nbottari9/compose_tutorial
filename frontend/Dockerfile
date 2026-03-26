FROM node:20 AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production=false

COPY . .

RUN npm run build

RUN npm prune --production

FROM node:20-alpine as runtime

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

COPY --from=builder /app/build /app/build

EXPOSE 3000

CMD ["node", "build/index.js"]