# Multi-Site WordPress Docker Setup

This repository provides a clean, scalable, and isolated environment for developing **multiple WordPress sites** using Docker and Docker Compose. Each site runs independently with its own database, volumes, ports, and container names, making it easy to manage 10+ projects locally.

---

## **Folder Structure**

Each WordPress site should have its own folder:

docker-wordpress/
├─ site1/
│ ├─ docker-compose.yml
│ ├─ .env
│ └─ wp-content/
├─ site2/
│ ├─ docker-compose.yml
│ ├─ .env
│ └─ wp-content/
...

yaml
Copy code

- **docker-compose.yml**: Service definitions for WordPress, MySQL, and phpMyAdmin.  
- **.env**: Environment variables for the site (DB credentials, ports, container names).  
- **wp-content/**: Local mount of WordPress themes, plugins, and uploads.

---

## **.env File Example**

```dotenv
# Unique site identifier
SITE_NAME=site1

# Database credentials
DB_NAME=wordpress1
DB_USER=wordpress1
DB_PASSWORD=designer1
DB_ROOT_PASSWORD=root1

# Ports
WORDPRESS_PORT=8080
PHPMYADMIN_PORT=8081
Change SITE_NAME for each site to avoid container conflicts.

Update database names, users, and passwords for each site.

Assign unique ports for WordPress and phpMyAdmin.

docker-compose.yml Overview
wordpress: WordPress PHP/Apache container

db: MySQL 8 database container

phpmyadmin: Optional database GUI container

Networks: Each site uses an isolated Docker bridge network (wp-network)

Volumes: Separate volumes for WordPress and database to avoid conflicts

Container names and volumes can be dynamically set using the .env file:

yaml
Copy code
container_name: wordpress_${SITE_NAME}
volumes:
  - wordpress_data_${SITE_NAME}:/var/www/html
Setup Instructions
Clone the repo:

bash
Copy code
git clone <repo-url> docker-wordpress
cd docker-wordpress
Copy the template for a new site:

bash
Copy code
cp -r site-template site1
cd site1
Update .env with:

SITE_NAME

Database credentials

Ports

Create wp-content folder:

bash
Copy code
mkdir wp-content
Start the site:

bash
Copy code
docker compose up -d
Access the site:

WordPress: http://localhost:<WORDPRESS_PORT>

phpMyAdmin: http://localhost:<PHPMYADMIN_PORT>

Managing Multiple Sites
Repeat the steps above for site2, site3, etc.

Make sure each .env uses unique ports and container names.

Each site folder is fully isolated, so you can start/stop containers independently:

bash
Copy code
docker compose down
docker compose up -d
Database Export / Import (Optional)
Use mysqldump or WP-CLI for quick backups and migrations:

bash
Copy code
# Export DB
docker compose exec -T db mysqldump -u ${DB_USER} -p${DB_PASSWORD} ${DB_NAME} --no-tablespaces > db.sql

# Import DB
docker compose exec -T db mysql -u ${DB_USER} -p${DB_PASSWORD} ${DB_NAME} < db.sql
Tips for Windows / WSL2 Users
Ensure the project drive (C: or H:) is shared in Docker Desktop.

Use absolute paths in docker-compose.yml if relative paths cause mount errors:

yaml
Copy code
volumes:
  - "C:/docker-wordpress/site1/wp-content:/var/www/html/wp-content"
Always create parent directories before running Docker Compose.

Adding a New Site
Copy an existing site folder:

bash
Copy code
cp -r site1 site2
Update .env with unique values.

Create wp-content folder for the new site.

Start containers:

bash
Copy code
docker compose up -d
Benefits of this Setup
Fully isolated sites, no conflicts between WordPress containers.

Easy to replicate for multiple projects.

Local development mirrors production setup (PHP, Apache, MySQL).

WP-CLI ready for fast database management.

Troubleshooting
Mount errors on Windows / WSL2:

Make sure all parent folders exist.

Share the drive in Docker Desktop.

Use absolute paths in docker-compose.yml instead of ./.

Port conflicts:

Make sure each site uses unique WORDPRESS_PORT and PHPMYADMIN_PORT.
