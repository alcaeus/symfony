Migrator Component Architecture
===============================

The Migrator component is designed to run migrations on deployment. Migrations can include database migrations (e.g.
schema changes), file system migrations (e.g. resizing images), or any other action that needs to be done.

Migration
---------

A migration is a single action to run at deploy time. It is defined by the following interface:
```php
interface Migration
{
    public function getId(): string;
    
    public function getCreateDate: \DateTimeImmutable;
    
    public function execute(): void;
}
```

MigrationSorter
---------------

The `MigrationSorter` interface defines how migrations are sorted. By default, they are sorted ascending by the create
date, but custom sorters can be applied.

```php
interface MigrationSorter
{
    public function sortMigrations(iterable $migrations): iterable;
}
```

MigrationRunner
---------------

The `MigrationRunner` interface defines a runner for migrations.
```php
interface MigrationRunner
{
    public function runMigrations();
}
```

The runner will have several dependencies:
* A set of migrations to consider
* A storage that stores which migrations have been executed

MigrationStorage
----------------

The storage is in charge of tracking migrations that have been executed and returning a list of migrations to execute:
```php
interface MigrationStorage
{
    /** @return list<string> Returns a list of IDs for executed migrations */
    public function getExecutedMigrationsIds(): array;
    
    public function markMigrationAsExecuted(Migration ...$migrations): void;
    
    public function isMigrationExecuted(Migration ...$migrations): bool;
}
```
