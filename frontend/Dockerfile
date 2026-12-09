# --- Step 1: Build ---
FROM node:18-alpine as build-stage

WORKDIR /app

# Copy file package
COPY package*.json ./
RUN npm install

# Copy all code
COPY . .

# Copy .env to receive environment variables
COPY .env .env

# Build (Create dist)
RUN npm run build

# --- Step 2: Nginx server ---
FROM nginx:alpine as production-stage

# Copy build file from step 1 to nginx folder
COPY --from=build-stage /app/dist /usr/share/nginx/html

# Copy Nginx configuration file
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]