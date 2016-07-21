VMS backend uses relational database, like [MySQL](https://www.mysql.com/downloads/) and [MariaDB](https://mariadb.org/) for storing data.

## Database Schema and Migration

The database schema defines in `database/migrations/` ([the directory](https://github.com/OpenISDM/VMS/tree/develop/database/migrations)). It helps `create`, `drop`, `alter` database tables by [Laravel Database Migration](https://laravel.com/docs/5.2/migrations).

For example, The `volunteers` table is created by `database/migrations/2015_09_15_055905_create_volunteers_table.php`. The `up()` function contains the columns, types and relation in `volunteers` table.

## Model

Model implements by [Laravel Eloquent ORM](https://laravel.com/docs/5.2/eloquent) for manipulating the database. Each table has a corresponding Model which **MUST** inherits `Illuminate\Database\Eloquent\Model` and **MAY** defines the relationship with other models/tables. Models exists in `app/*.php`, like `Volunteer.php`

### Volunteer (or User) Model

#### Purpose

#### Relationships

### Project Model

#### Purpose

#### Relationships

### ApiKey Model

#### Purpose

#### Relationships