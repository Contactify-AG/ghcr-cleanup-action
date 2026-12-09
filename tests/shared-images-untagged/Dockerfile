FROM node:24.15.0-alpine3.23 AS base-image
WORKDIR /app

FROM base-image
ENV NODE_ENV=production
ENV PORT=3000
USER 1000
HEALTHCHECK CMD ["sh", "-c", "curl --fail http://localhost:3000 || exit 1"]
EXPOSE 3000
