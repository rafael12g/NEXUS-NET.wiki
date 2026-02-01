## 🚀 Installation

### Prerequisites
- Node.js 18+
- npm
- Docker (optional, for container management)
- MySQL database

### Install
```bash
# Clone the repo
git clone https://github.com/rafael12g/NEXUS-NET.git
cd NEXUS-NET

# Install dependencies
npm install

# Configure environment (create a .env file)
# See Configuration below
```

### Configuration (.env)

Create a `.env` file at the project root with your database settings:

```env
DB_HOST=localhost
DB_USER=root
DB_PASS=
DB_NAME=nexus_net
PORT=3000
SESSION_SECRET=your_secure_secret
```

### Database

The database is initialized automatically from `schema.sql` on first start. You can also import it manually if needed.

### Run

```bash
# Start the server
npm start
```

Or on Windows, simply double‑click `start.bat`.

The server starts at `http://localhost:3000`.

### Docker Configuration (Optional)

To enable Docker management, ensure Docker Engine is accessible:

**Linux/Mac:**
- The Unix socket `/var/run/docker.sock` must be accessible
- The Node.js user must have Docker permissions

**Windows:**
- Docker Desktop must be installed and running
- The app connects automatically via the named pipe `//./pipe/docker_engine` (secure)

**Connection test:** verify Docker responds with `docker ps`.

### Docker Compose (recommended)

Use `docker-compose.yml` (DB auto‑initialized + app):
- DB exposed locally on `127.0.0.1:3306`
- CPU/RAM limits + log rotation
- env vars (DB_*, COOKIE_SECURE, TRUST_PROXY)