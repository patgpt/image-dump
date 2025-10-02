# Image Dump Project

A comprehensive development environment featuring **PostgreSQL with pgvector**, **Memgraph graph database with MAGE extensions**, and **Kali Linux** container for penetration testing and development work.

## 🚀 Features

### Database Stack
- **PostgreSQL 16** with **pgvector** extension for vector similarity search
- **Memgraph** graph database with **MAGE** (Memgraph Advanced Graph Extensions)
- **Memgraph Lab** - Modern web interface for graph database management

### Development Environment
- **Kali Linux** container with Docker-in-Docker support
- Configurable user environment with persistent storage
- GUI application support with shared memory

## 📋 Prerequisites

- **Docker** and **Docker Compose** installed
- **Git** for version control
- **At least 4GB RAM** available for containers
- **Modern CPU** (Apple Silicon or x86_64)

## 🛠️ Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd image-dump
```

### 2. Configure Environment Variables
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env with your preferred settings
nano .env  # or use your preferred editor
```

**Important Environment Variables:**
- `POSTGRES_PASSWORD` - Set a strong password for PostgreSQL
- `PASSWORD` - Set a strong password for Kali Linux container
- `CUSTOM_USER` - Your preferred username for Kali Linux (default: patrick)

### 3. Choose Your Setup Mode

#### Option A: Memgraph + PostgreSQL + pgvector
```bash
cd memgraph-pgvector
docker-compose up -d
```

#### Option B: Kali Linux Container (DinD Mode)
```bash
cd kali
docker-compose --profile dind up -d
```

#### Option C: Kali Linux Container (Host Docker Socket)
```bash
cd kali
docker-compose --profile sock up -d
```

#### Option D: Run Everything Together
```bash
# Start Memgraph stack
cd memgraph-pgvector
docker-compose up -d

# Start Kali Linux in new terminal
cd ../kali
docker-compose --profile dind up -d
```

## 🔧 Configuration

### Database Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | postgres | PostgreSQL username |
| `POSTGRES_PASSWORD` | *required* | PostgreSQL password |
| `POSTGRES_DB` | skynet | PostgreSQL database name |
| `POSTGRES_PORT` | 5432 | PostgreSQL port |
| `MEMGRAPH_PORT` | 7687 | Memgraph Bolt protocol port |
| `MEMGRAPH_HTTP_PORT` | 7444 | Memgraph HTTP port |
| `MEMGRAPH_LAB_PORT` | 3000 | Memgraph Lab web interface port |

### Kali Linux Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `CUSTOM_USER` | patrick | Container username |
| `PASSWORD` | *required* | Container password |

## 🎯 Usage

### Accessing Services

#### Memgraph Lab (Graph Database Interface)
- **URL:** http://localhost:3000
- **Default connection:** memgraph:7687

#### PostgreSQL Database
- **Host:** localhost
- **Port:** 5432 (or your configured port)
- **Database:** skynet (or your configured database)
- **Username:** postgres (or your configured user)
- **Password:** Your configured password

#### Kali Linux Container
- **SSH Access:** `ssh patrick@localhost -p 2222`
- **Password:** Your configured password
- **Web Interface:** http://localhost:3001 (HTTPS)

### Docker Commands

```bash
# View running containers
docker-compose ps

# View logs
docker-compose logs [service-name]

# Stop all services
docker-compose down

# Stop and remove volumes (WARNING: This deletes data!)
docker-compose down -v

# Restart a specific service
docker-compose restart [service-name]
```

## 📚 Documentation Links

### Core Technologies
- **[pgvector Documentation](https://github.com/pgvector/pgvector)** - PostgreSQL vector similarity search
- **[Memgraph Documentation](https://memgraph.com/docs)** - Graph database platform
- **[MAGE (Memgraph Advanced Graph Extensions)](https://github.com/memgraph/mage)** - Graph algorithms and extensions
- **[Memgraph Lab](https://github.com/memgraph/lab)** - Web interface for Memgraph

### Container Technologies
- **[Docker Documentation](https://docs.docker.com)** - Container platform
- **[Docker Compose](https://docs.docker.com/compose)** - Multi-container orchestration
- **[Kali Linux Docker](https://hub.docker.com/r/lscr.io/linuxserver/kali-linux)** - Official Kali Linux container

### Database Clients
- **[pgAdmin](https://www.pgadmin.org)** - PostgreSQL GUI client
- **[DBeaver](https://dbeaver.io)** - Universal database client
- **[Memgraph Python](https://github.com/memgraph/memgraph-python)** - Python client for Memgraph

## 🔍 Troubleshooting

### Common Issues

#### Port Conflicts
If you encounter port conflicts, modify the port mappings in your `.env` file:
```bash
POSTGRES_PORT=5433
MEMGRAPH_LAB_PORT=3001
```

#### Memory Issues
For systems with limited RAM, reduce container resources:
```yaml
# Add to docker-compose.yml
deploy:
  resources:
    limits:
      memory: 2G
```

#### Kali Linux Container Issues
- Ensure Docker is running on the host system
- Check that the user exists in the container: `docker-compose exec kali-sock whoami`
- For GUI applications, ensure proper X11 forwarding is configured

#### Database Connection Issues
- Verify containers are running: `docker-compose ps`
- Check logs: `docker-compose logs postgres`
- Test connection: `pg_isready -h localhost -p 5432`

### Getting Help

1. Check the **logs** for detailed error messages
2. Verify your **environment variables** are correctly set
3. Ensure all **prerequisites** are installed
4. Review the **documentation links** above

## 🚧 Development

### Project Structure
```
image-dump/
├── .env                    # Environment variables (create from .env.example)
├── .env.example           # Environment template
├── README.md             # This file
├── memgraph-pgvector/    # Graph database + vector search stack
│   └── docker-compose.yml
└── kali/                 # Kali Linux development environment
    ├── .env
    └── docker-compose.yml
```

### Adding New Services

1. Create a new directory under the project root
2. Add a `docker-compose.yml` file
3. Update this README with setup instructions
4. Add any new environment variables to `.env.example`

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source. Please check the individual component licenses:
- pgvector: PostgreSQL License
- Memgraph: Memgraph Community License
- MAGE: Apache License 2.0
- Kali Linux Docker: LinuxServer.io License

## 🙏 Acknowledgments

- **pgvector team** for the amazing vector similarity search extension
- **Memgraph team** for the powerful graph database platform
- **LinuxServer.io** for the excellent Kali Linux container
- **Docker community** for making containerization accessible

---

**Happy coding! 🎉**
