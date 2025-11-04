# Shopware Frontends Docker Setup

A clean, out-of-the-box Docker environment for experimenting with Shopware Frontends (headless e-commerce).

## What's Included

- **Shopware 6 Backend** (v6.6.10.2) - Complete e-commerce backend with admin panel
- **MySQL Database** - Bundled with Shopware container
- **Nuxt.js Frontend** - Vue 3 demo store template
- **Docker Compose** - Easy multi-container orchestration

## Prerequisites

- Docker Desktop or Docker Engine with Docker Compose
- Git (for cloning Shopware Frontends template)
- 4GB+ RAM available
- Ports 3000 and 8000 available

## Quick Start

### 1. Initialize Frontend

First, download the official Shopware Frontends demo store template:

```bash
cd frontend
npx tiged shopware/frontends/templates/vue-demo-store .
```

This will download the latest vue-demo-store template into the `frontend` directory.

### 2. Start Docker Containers

Start both Shopware backend and frontend:

```bash
docker-compose up -d
```

Wait 2-3 minutes for Shopware to fully initialize (first startup takes longer).

### 3. Get API Access Key

1. Open Shopware Admin: http://localhost:8000/admin
2. Login with default credentials:
   - **Username:** `admin`
   - **Password:** `shopware`
3. Navigate to: **Settings → Sales Channels**
4. Click on **Storefront** or **Headless** sales channel
5. Copy the **API access key** (format: `SWSCBHFSNTVMAWNZDNFKSHLAYW`)

### 4. Configure Frontend

Edit `frontend/.env` and update the access token:

```bash
SHOPWARE_ENDPOINT=http://shopware
SHOPWARE_ACCESS_TOKEN=your-actual-access-key-here
```

### 5. Access Your Store

- **Frontend Store:** http://localhost:3000
- **Shopware Admin:** http://localhost:8000/admin
- **Shopware API:** http://localhost:8000/store-api

## Usage

### Start/Stop Containers

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f

# Restart frontend only
docker-compose restart frontend
```

### Frontend Development

The frontend container has hot-reload enabled. Any changes to files in `frontend/` will automatically refresh.

```bash
# View frontend logs
docker-compose logs -f frontend

# Rebuild frontend container
docker-compose up -d --build frontend
```

### Shopware Admin Access

- URL: http://localhost:8000/admin
- User: `admin`
- Pass: `shopware`

Use the admin panel to:
- Manage products and categories
- Configure payment and shipping methods
- Edit CMS pages
- Manage sales channels
- View orders and customers

### Database Access

MySQL is accessible on port 3306:

- **Host:** `localhost`
- **Port:** `3306`
- **Database:** `shopware`
- **User:** `shopware`
- **Password:** `shopware`

```bash
# Connect via Docker
docker exec -it shopware_backend mysql -u shopware -pshopware shopware
```

## Project Structure

```
.
├── docker-compose.yml        # Multi-container configuration
├── frontend/
│   ├── Dockerfile            # Node.js container for Nuxt app
│   ├── .env                  # Environment configuration
│   ├── nuxt.config.ts        # Nuxt configuration
│   ├── package.json          # Node dependencies
│   └── ...                   # Vue components, pages, etc.
└── README.md                 # This file
```

## Troubleshooting

### Frontend can't connect to backend

1. Verify Shopware is running: `docker-compose ps`
2. Check Shopware health: http://localhost:8000/api/_info/health-check
3. Verify the access token in `frontend/.env`
4. Check CORS settings in Shopware admin

### Shopware admin not loading

1. Wait 2-3 minutes after first startup
2. Check logs: `docker-compose logs shopware`
3. Restart: `docker-compose restart shopware`

### Port already in use

Change ports in `docker-compose.yml`:

```yaml
services:
  shopware:
    ports:
      - "8080:80"  # Change 8000 to 8080
  frontend:
    ports:
      - "3001:3000"  # Change 3000 to 3001
```

### Frontend node_modules issues

```bash
# Remove node_modules and reinstall
rm -rf frontend/node_modules
docker-compose up -d --build frontend
```

## Customization

### Using Different Shopware Version

Edit `docker-compose.yml`:

```yaml
services:
  shopware:
    image: dockware/shopware:6.5.8.0  # Change version
```

Available versions: https://hub.docker.com/r/dockware/shopware/tags

### Using Blank Template Instead

For a clean slate without demo components:

```bash
cd frontend
rm -rf ./*
npx tiged shopware/frontends/templates/vue-blank .
```

### Adding Custom Domain

1. Edit `/etc/hosts` (Linux/Mac) or `C:\Windows\System32\drivers\etc\hosts` (Windows):

```
127.0.0.1    my-shop.local
```

2. Update `frontend/.env`:

```bash
SHOPWARE_ENDPOINT=http://my-shop.local:8000
```

3. Access at: http://my-shop.local:3000

## Production Deployment

This setup is for **local development only**. For production:

1. Use production-grade images (not dockware)
2. Enable SSL/TLS certificates
3. Set strong database passwords
4. Configure proper CORS policies
5. Set up CDN for assets
6. Implement caching strategies
7. Use `npm run build` for frontend

## Resources

- **Shopware Frontends:** https://frontends.shopware.com
- **Documentation:** https://developer.shopware.com/frontends/
- **GitHub:** https://github.com/shopware/frontends
- **Dockware:** https://dockware.io

## License

This setup is provided as-is for experimentation. Shopware and Shopware Frontends are subject to their respective licenses.

## Support

For issues with:
- **This setup:** Create an issue in your repository
- **Shopware Frontends:** https://github.com/shopware/frontends/discussions
- **Shopware 6:** https://forum.shopware.com
