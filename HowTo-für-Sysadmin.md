# Server Prerequisites

- PHP 5.5.x (tested with 5.5.3)
- MySQL (other databases might work, check the medoo framework)
- Apache 2.4

# Initial Deploy

### Database setup
Check out the folder `other/sqlDumps`. There is an SQL file that creates the database. We also tried to make sure
to provide migrations in case updates are needed.

### Configuration

Make adjustments in `config.inc.php`

 - Database parameters (`$config_db`)
 - Set base URL (`$config_baseurl`)

### File permissions

Create files and adjust CHMOD for
 
- config_current_fahrt_id (rw-rw-rw-)
- passwd/users.txt (rw-rw-rw-) `cp passwd/users.example.txt passwd/users.txt`

# Updating

_TODO_