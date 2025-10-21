# Odoo 19 Docker Setup

This repository contains a complete Docker setup for running Odoo 19 with PostgreSQL 17.

## 📁 Directory Structure

```
odoo19-docker/
├── addons/                 # Custom Odoo modules/addons
├── config/
│   └── odoo.conf          # Odoo configuration file
├── logs/                  # Odoo log files
├── docker-compose.yml     # Docker Compose configuration
└── README.md             # This file
```

## 🔐 Master Password (Admin Password)

### What is the Master Password?

The **master password** (also called admin password) is a security feature that protects Odoo's database manager. It's required when you:
- Create new databases
- Delete databases  
- Backup/restore databases
- Access the database manager at `/web/database/manager`

### Where to Change the Master Password

The master password is configured in `config/odoo.conf`:

```ini
[options]
admin_passwd = sigmaodoo    # <-- This is your master password
db_host = db
db_port = 5432
db_user = odoo
db_password = odoo
addons_path = /usr/lib/python3/dist-packages/odoo/addons,/mnt/extra-addons
logfile = /var/log/odoo/odoo.log
```

### Security Warning

If you see a message like:
```
Warning, your Odoo database manager is not protected. To secure it, we have generated the following master password for it: kzf5-xz4s-8zmg
```

This means:
1. Either your `admin_passwd` is too simple (like "admin")
2. Or Odoo couldn't read your configuration file properly

**Solution:** Set a strong password in `config/odoo.conf` and restart the container.

## 🚀 How to Run

### Start Odoo (First Time)
```bash
cd /path/to/odoo19-docker
sudo docker-compose up -d
```

### Access Odoo
- **URL:** http://localhost:8070
- **Port:** 8070 (mapped to avoid conflicts with other Odoo instances)

## 🛠️ Management Commands

### Check Running Containers
```bash
sudo docker ps
```

### View Logs
```bash
# View all logs
sudo docker logs odoo19

# Follow logs in real-time
sudo docker logs -f odoo19

# View recent logs
sudo docker logs odoo19 --tail 50
```

### Stop Containers
```bash
sudo docker-compose down
```

### Restart Containers
```bash
sudo docker-compose restart

# Or restart only Odoo
sudo docker-compose restart odoo
```

### Start/Stop Individual Services
```bash
# Start only database
sudo docker-compose start db

# Stop only Odoo
sudo docker-compose stop odoo
```

## 🧹 Clean/Reset Everything

### Option 1: Clean and Restart (Keeps Volumes)
```bash
sudo docker-compose down
sudo docker-compose up -d
```

### Option 2: Complete Clean (Removes All Data)
```bash
# Stop containers
sudo docker-compose down

# Remove volumes (THIS DELETES ALL DATABASES!)
sudo docker volume rm odoo19-data db19-data

# Or remove all unused volumes
sudo docker volume prune -f

# Start fresh
sudo docker-compose up -d
```

### Option 3: Nuclear Option (Complete Reset)
```bash
# Stop and remove everything
sudo docker-compose down -v --remove-orphans

# Remove images (optional)
sudo docker rmi odoo:19 postgres:17

# Clean system
sudo docker system prune -f

# Start fresh
sudo docker-compose up -d
```

## 📋 Configuration Details

### Container Information
- **Odoo Container:** `odoo19`
- **Database Container:** `odoo19-db`
- **Network:** `odoo19-docker_default`

### Port Mapping
- **Host Port:** 8070
- **Container Port:** 8069
- **Database Port:** 5432 (internal only)

### Volume Mapping
- `odoo19-data:/var/lib/odoo` - Odoo data files
- `db19-data:/var/lib/postgresql/data` - PostgreSQL data
- `./addons:/mnt/extra-addons` - Custom addons
- `./config/odoo.conf:/etc/odoo/odoo.conf` - Configuration
- `./logs:/var/log/odoo` - Log files

### Database Credentials
- **Host:** db
- **Database:** postgres
- **Username:** odoo
- **Password:** odoo

## 🔧 Troubleshooting

### Common Issues

1. **Port 8070 already in use**
   ```bash
   # Check what's using the port
   sudo netstat -tulpn | grep 8070
   
   # Change port in docker-compose.yml
   ports:
     - "8071:8069"  # Use different port
   ```

2. **Permission denied errors**
   ```bash
   # Fix directory permissions
   sudo chmod 777 logs/ addons/
   ```

3. **Container won't start**
   ```bash
   # Check container status
   sudo docker ps -a
   
   # View container logs
   sudo docker logs odoo19
   ```

4. **Database connection errors**
   ```bash
   # Restart database first
   sudo docker-compose restart db
   
   # Then restart Odoo
   sudo docker-compose restart odoo
   ```

### Log File Locations
- **Container logs:** `sudo docker logs odoo19`
- **Odoo log files:** `./logs/odoo.log` (if working)
- **PostgreSQL logs:** `sudo docker logs odoo19-db`

## 📝 Adding Custom Modules

1. Place your custom modules in the `addons/` directory
2. Restart Odoo container:
   ```bash
   sudo docker-compose restart odoo
   ```
3. Go to Apps in Odoo and update the app list
4. Install your custom modules

## 🔄 Multiple Odoo Instances

To run multiple Odoo versions simultaneously:

1. **Create separate directories** for each version
2. **Use different ports** in docker-compose.yml:
   ```yaml
   ports:
     - "8069:8069"  # Odoo 17
     - "8070:8069"  # Odoo 19 (this setup)
     - "8071:8069"  # Odoo 18
   ```
3. **Use different container names** and volume names

## 📞 Support

If you encounter issues:
1. Check the logs: `sudo docker logs odoo19`
2. Verify containers are running: `sudo docker ps`
3. Try a clean restart with volume cleanup
4. Check this README for common solutions

---

**Important Notes:**
- Always backup your data before cleaning volumes
- The master password protects database operations, not user logins
- Custom addons in `addons/` directory will persist across restarts
- Database data is stored in Docker volumes and persists across container restarts