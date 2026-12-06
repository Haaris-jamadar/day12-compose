cd ~/day12-compose

cat > README.md <<'EOF'
# Day 12 – Docker Compose: Flask, PostgreSQL and Redis

## Project Overview

This project demonstrates a multi-container application using Docker Compose.

The application uses:
- **Flask:** Python web application.
- **PostgreSQL:** Persistent database for storing visit records.
- **Redis:** In-memory counter for tracking page hits.
- **Docker Compose:** Manages all three services.

## Architecture

```mermaid
flowchart TD
    A[User / Browser] -->|Port 5000| B[Flask Web App]
    B -->|Increment page hits| C[Redis]
    B -->|Store visit records| D[PostgreSQL]
    D --> E[(pgdata Named Volume)]
