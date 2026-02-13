# pgsql-to-mysql

A lightweight CLI tool that converts PostgreSQL dump files into MySQL-compatible SQL.

## Features

- Converts PostgreSQL `CREATE TABLE` to MySQL syntax
- Maps common data types (SERIAL, UUID, JSONB, BOOLEAN, etc.)
- Converts sequences to AUTO_INCREMENT
- Removes PostgreSQL-specific directives
- UTF-8 compatible output
- Designed for migration workflows

## Supported Conversions

- SERIAL → INT AUTO_INCREMENT
- BIGSERIAL → BIGINT AUTO_INCREMENT
- UUID → CHAR(36)
- JSONB → JSON
- BOOLEAN → TINYINT(1)
- BYTEA → LONGBLOB

## Usage

```bash
pgsql-to-mysql input.sql output.sql
