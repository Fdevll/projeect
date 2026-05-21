# Use an official Node.js image as the base
FROM node:20-alpine

# Set the working directory in the container
WORKDIR /app

# Install native dependencies for node-gyp (sqlite3)
RUN apk add --no-cache python3 py3-setuptools make g++

# Copy package files
COPY package*.json ./

# Install dependencies (only production if possible, but we need build tools for webpack)
RUN npm ci

# Copy the rest of the application code
COPY . .

# Build assets using webpack
RUN npm run build

# Expose the application port
EXPOSE 8080

# Define environment variables
ENV NODE_ENV=production
ENV PATH=/app/node_modules/.bin:$PATH

# Run migrations and start the server
CMD ["npm", "start"]
