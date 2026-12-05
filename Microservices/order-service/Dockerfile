# Use a lightweight official Node.js LTS image
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --omit=dev
# Copy the rest of the application source code
COPY . .
# Expose the port defined in app.js
EXPOSE 3002
# Start the service
CMD ["node", "app.js"]