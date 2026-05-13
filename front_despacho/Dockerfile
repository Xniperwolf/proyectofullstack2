FROM node:20-alpine AS build

WORKDIR /app

ARG VITE_API_URL_VENTAS
ARG VITE_API_URL_DESPACHOS
ENV VITE_API_URL_VENTAS=${VITE_API_URL_VENTAS}
ENV VITE_API_URL_DESPACHOS=${VITE_API_URL_DESPACHOS}

COPY package.json package-lock.json ./
RUN npm ci --silent

COPY . .
RUN npm run build

FROM nginx:stable-alpine AS production
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /usr/share/nginx/html
COPY --from=build /app/dist /usr/share/nginx/html
RUN chown -R appuser:appgroup /usr/share/nginx/html
USER appuser
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
