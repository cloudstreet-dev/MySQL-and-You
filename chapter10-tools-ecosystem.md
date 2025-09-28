# Chapter 10: MySQL Tools and Ecosystem

## MySQL Workbench

The official visual tool for MySQL:

### Key Features
- **SQL Development**: Editor with syntax highlighting and auto-completion
- **Data Modeling**: Visual database design and reverse engineering
- **Server Administration**: User management, backup, monitoring
- **Migration Wizard**: Import from other database systems
- **Performance Dashboard**: Real-time server metrics

### Advanced Workbench Features

```sql
-- Visual Explain Plans
EXPLAIN SELECT * FROM orders WHERE customer_id = 1;
-- View graphical execution plan in Workbench

-- Performance Reports
-- Access via Performance > Dashboard
-- Monitor queries, I/O, connections in real-time
```

## phpMyAdmin

Web-based MySQL administration:

### Installation

```bash
# Ubuntu/Debian
sudo apt install phpmyadmin

# Configure with Apache
sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
```

### Features
- Browser-based interface
- Multi-language support
- Import/Export wizards
- Query builder
- User management

## Command Line Tools

### mysql CLI

```bash
# Advanced usage
mysql -u root -p --prompt="(\u@\h) [\d]> "

# Execute SQL from file
mysql -u root -p < script.sql

# Batch mode for scripting
mysql -u root -p -B -e "SELECT * FROM users" mydb

# XML output
mysql -u root -p --xml -e "SELECT * FROM users" mydb

# Vertical output
mysql -u root -p -e "SELECT * FROM users\G" mydb
```

### mysqlcheck

```bash
# Check all tables
mysqlcheck -u root -p --all-databases

# Repair tables
mysqlcheck -u root -p --repair mydb

# Optimize tables
mysqlcheck -u root -p --optimize mydb

# Analyze tables
mysqlcheck -u root -p --analyze mydb
```

### mysqlslap

Load testing tool:

```bash
# Simple benchmark
mysqlslap -u root -p --auto-generate-sql --concurrency=10 --iterations=100

# Custom query benchmark
mysqlslap -u root -p --concurrency=50 --iterations=10 --query="SELECT * FROM products WHERE category='electronics'"

# Detailed output
mysqlslap -u root -p --auto-generate-sql --concurrency=10 --iterations=5 --verbose
```

## Modern GUI Tools

### DBeaver

Universal database tool:
- Supports multiple databases
- Advanced SQL editor
- Data visualization
- ER diagrams
- Free and open source

### TablePlus

Modern native app:
- Clean interface
- Fast performance
- Multi-tab support
- Built-in SSH tunneling
- Available for Mac, Windows, Linux

### HeidiSQL

Windows-focused tool:
- Lightweight
- Session management
- Bulk table editor
- Query builder
- Free and open source

## Monitoring Tools

### Percona Monitoring and Management (PMM)

```bash
# Install PMM Server (Docker)
docker run -d \
  -p 443:443 \
  --volumes-from pmm-data \
  --name pmm-server \
  percona/pmm-server:2

# Install PMM Client
wget https://www.percona.com/downloads/pmm2/...
sudo dpkg -i pmm2-client*.deb

# Configure client
pmm-admin config --server-insecure-tls --server-url=https://admin:admin@pmm-server
pmm-admin add mysql --username=root --password=pass
```

### Prometheus + Grafana

```yaml
# docker-compose.yml
version: '3'
services:
  mysql-exporter:
    image: prom/mysqld-exporter
    environment:
      DATA_SOURCE_NAME: "user:password@(mysql:3306)/"
    ports:
      - 9104:9104

  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - 9090:9090

  grafana:
    image: grafana/grafana
    ports:
      - 3000:3000
```

## Development Tools

### Database Migration Tools

**Flyway**:
```bash
# Migration file: V1__Create_users_table.sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

# Run migrations
flyway -url=jdbc:mysql://localhost:3306/mydb -user=root -password=pass migrate
```

**Liquibase**:
```xml
<!-- changelog.xml -->
<databaseChangeLog>
    <changeSet id="1" author="john">
        <createTable tableName="users">
            <column name="id" type="int">
                <constraints primaryKey="true"/>
            </column>
            <column name="name" type="varchar(100)"/>
        </createTable>
    </changeSet>
</databaseChangeLog>
```

### ORM Libraries

**Python - SQLAlchemy**:
```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(String(100))

engine = create_engine('mysql+pymysql://root:pass@localhost/mydb')
Base.metadata.create_all(engine)
```

**Node.js - Sequelize**:
```javascript
const { Sequelize, DataTypes } = require('sequelize');
const sequelize = new Sequelize('mysql://root:pass@localhost:3306/mydb');

const User = sequelize.define('User', {
    name: {
        type: DataTypes.STRING,
        allowNull: false
    }
});

await sequelize.sync();
```

**PHP - Eloquent**:
```php
use Illuminate\Database\Eloquent\Model;

class User extends Model {
    protected $fillable = ['name', 'email'];
}

// Usage
$user = User::create(['name' => 'John', 'email' => 'john@example.com']);
```

## Cloud MySQL Services

### AWS RDS for MySQL

```bash
# Create RDS instance
aws rds create-db-instance \
    --db-instance-identifier mydb \
    --db-instance-class db.t3.micro \
    --engine mysql \
    --master-username admin \
    --master-user-password password \
    --allocated-storage 20

# Connect
mysql -h mydb.xxx.rds.amazonaws.com -u admin -p
```

### Google Cloud SQL

```bash
# Create instance
gcloud sql instances create mydb \
    --database-version=MYSQL_8_0 \
    --tier=db-n1-standard-1 \
    --region=us-central1

# Connect
gcloud sql connect mydb --user=root
```

### Azure Database for MySQL

```bash
# Create server
az mysql server create \
    --resource-group mygroup \
    --name mydemoserver \
    --location westus \
    --admin-user myadmin \
    --admin-password Password123!
```

## Performance Analysis Tools

### pt-query-digest

```bash
# Install Percona Toolkit
sudo apt install percona-toolkit

# Analyze slow query log
pt-query-digest /var/log/mysql/slow.log

# Analyze general log
pt-query-digest --type genlog /var/log/mysql/general.log
```

### MySQLTuner

```bash
# Download and run
wget https://raw.githubusercontent.com/major/MySQLTuner-perl/master/mysqltuner.pl
perl mysqltuner.pl --user root --pass password
```

## Proxy and Load Balancers

### ProxySQL

```sql
-- Configure ProxySQL
INSERT INTO mysql_servers(hostgroup_id, hostname, port)
VALUES (0, '192.168.1.10', 3306);

INSERT INTO mysql_users(username, password, default_hostgroup)
VALUES ('app_user', 'password', 0);

LOAD MYSQL SERVERS TO RUNTIME;
LOAD MYSQL USERS TO RUNTIME;
```

### HAProxy

```
listen mysql-cluster
    bind 0.0.0.0:3306
    mode tcp
    balance roundrobin
    server mysql1 192.168.1.10:3306 check
    server mysql2 192.168.1.11:3306 check
```

## Comparison Tools

### MySQL Utilities

```bash
# Compare databases
mysqldbcompare --server1=root@localhost --server2=root@remotehost db1:db2

# Compare and sync data
mysqldbsync --server1=root@localhost --server2=root@remotehost db1:db2
```

## Best Tool Selection

**For Development**:
- MySQL Workbench or DBeaver
- Version control for schema (Flyway/Liquibase)
- ORM for application development

**For Administration**:
- MySQL Workbench for visual management
- Percona Toolkit for analysis
- PMM or Prometheus/Grafana for monitoring

**For Cloud**:
- Managed services (RDS, Cloud SQL)
- Automated backups
- Built-in monitoring

## Summary

The MySQL ecosystem offers tools for every need:
- GUI tools for visual management
- Command-line tools for automation
- Monitoring solutions for performance
- Cloud services for scalability
- Development tools for integration

Choose tools that match your workflow, team skills, and project requirements. The best tool is the one that helps you work efficiently and reliably.

---

*Next: [Appendix A: SQL Keywords Glossary](appendix-a-glossary.md)*