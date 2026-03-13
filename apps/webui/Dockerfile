FROM node:22-alpine AS builder

# Install pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

WORKDIR /app

# Copy workspace root files
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./

# Copy all workspace packages needed by webui
COPY packages/shared ./packages/shared
COPY apps/webui ./apps/webui

# Install dependencies
RUN pnpm install --frozen-lockfile

# Build all packages in order
RUN pnpm --filter @mobvibe/shared build

# Set build argument for Gateway URL
ARG VITE_GATEWAY_URL=http://localhost:3005
ENV VITE_GATEWAY_URL=$VITE_GATEWAY_URL

# Build webui
RUN pnpm --filter webui build

# Production image
FROM nginx:alpine

# Copy built static files
COPY --from=builder /app/apps/webui/dist /usr/share/nginx/html

# Copy custom Nginx configuration
COPY apps/webui/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
