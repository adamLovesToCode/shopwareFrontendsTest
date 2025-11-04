FROM node:22-alpine

WORKDIR /app

# Install pnpm (recommended package manager for Shopware Frontends)
RUN npm install -g pnpm

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application files
COPY . .

# Expose port 3000
EXPOSE 3000

# Start development server
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
