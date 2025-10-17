# Use official Node image as base
FROM node:18-alpine

# Create app directory
WORKDIR /app

# Copy package files & install deps (leverage Docker cache)
COPY package*.json ./
RUN npm install --production

# Copy source
COPY . .

# Expose port
EXPOSE 5000

# Start app
CMD ["node", "server.js"]

