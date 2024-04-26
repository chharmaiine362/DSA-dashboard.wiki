# Prerequisites
Before you can start the setup, please fulfil the requirements below!

## Requirements

**Knowledge Requirements**
- Understanding of Docker concepts: Containeristion, Dockerfiles, and docker-compose.
- Familiarity with Python libraries like pandas, NumPy, and scikit-learn.
- Basic skills in managing MySQL databases for running of queries and setting up tables.

**Hardware Requirements**
- Minimum dual-core processor (Intel i5 or equivalent) for development, quad-core or higher for production environments.
- At least 8 GB for development, 16 GB or more recommended for production environments to handle multiple services and data processing needs efficiently.
- Minimum 20 GB of free disk space for initial setup, logs, database files, and backups. SSDs are recommended for better performance.

**Software Requirements**
- Windows, macOS, and Linux
- Docker CE (Community Edition) version 19.03 or newer installed and running.
- Docker Compose version 1.27 or newer to manage multi-container Docker applications using YAML files.
- Python 3.8 or newer for running the backend Python application.
- Git for version control and to clone the repository.
- Internet Access to download necessary Docker images.
- Ensure that necessary ports (e.g., 3306 for MySQL, 8000 for web applications) are open and not blocked by firewall or security software.


## Environment Configuration

### Docker Configuration
**Configure a Docker network to facilitate communication between containers in the docker-compose.yml file:**

`networks:
rojak_network:
driver: bridge`

**Setting up of Docker volumes for persistent data storage especially for the MySQL database to ensure that data is not lost when the container is stopped or restarted:**
`volumes:
Mysql_data:
driver: local`

### Environmental Variables
**You will define environment variables directly in the docker-compose.yml for secure management of configuration settings:**

MYSQL_ROOT_PASSWORD=root_password
MYSQL_DATABASE=sg_attractions
MYSQL_USER=user
MYSQL_PASSWORD=password
