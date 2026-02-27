FROM node:18-alpine AS builder

WORKDIR /app

COPY client/package*.json ./
RUN npm install

COPY client/ .
# Copy server types needed for cross-package imports
COPY server/src/types.ts /server/src/types.ts

ARG VITE_GOOGLE_CLIENT_ID
ARG VITE_API_URL
ARG VITE_WEBHOOK_BASE_URL
ARG VITE_DEV_LOGIN=false
ENV VITE_GOOGLE_CLIENT_ID=$VITE_GOOGLE_CLIENT_ID
ENV VITE_API_URL=$VITE_API_URL
ENV VITE_WEBHOOK_BASE_URL=$VITE_WEBHOOK_BASE_URL
ENV VITE_DEV_LOGIN=$VITE_DEV_LOGIN

RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY client/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
