---
name: dbml-schema
description: Generate or update a schema.dbml file (DBML, Database Markup Language) that documents a project's database from its real schema sources such as migrations, Prisma schema, SQL DDL, or ORM models. Use when the user asks for an ER diagram, a DBML file, database documentation, or to refresh schema.dbml after schema changes.
---

# DBML schema

Produce a `schema.dbml` that matches the database the project actually creates, grouped by domain and annotated with intent. Use only syntax documented at https://dbml.dbdiagram.io/docs.

## 1. Find the schema sources

Look for the source of truth before writing anything. Check, in this order of trust:

1. Migrations that are applied in order (`migrations/`, `db/migrate/`, `prisma/migrations/`, `alembic/versions/`, `drizzle/`, `supabase/migrations/`). The final state after all migrations is what counts.
2. Declarative schema files: `schema.prisma`, `schema.sql`, `structure.sql`, `db/schema.rb`, Drizzle `schema.ts`.
3. ORM models: SQLAlchemy, Django `models.py`, TypeORM / Sequelize entities, ActiveRecord models, GORM structs.

If sources disagree, prefer migrations and tell the user about the mismatch. If there is no schema source at all, ask the user where the schema lives instead of inventing tables.

If `schema.dbml` already exists, read it first and update it in place. Keep existing `Note`s, `TableGroup`s and ordering unless they are now wrong.

## 2. Map the schema to DBML

- Use the database names (after `@map`, `@@map`, `db_table`, `__tablename__`, naming conventions), not class names.
- Use the column types the database uses (`integer`, `bigint`, `varchar(255)`, `text`, `timestamp`, `jsonb` ...). Quote types with spaces: `id "bigint unsigned" [pk]`.
- Column settings: `pk`, `increment`, `unique`, `not null`, `null`, `default: ...`, `note: '...'`.
- Defaults: numbers and `true` / `false` / `null` unquoted, strings in single quotes, SQL expressions in backticks (`` default: `now()` ``).
- Composite keys and indexes go in an `indexes { }` block: `(a, b) [pk]`, `(a, b) [unique]`, `col [name: 'idx_name']`.
- Enums: an `Enum name { }` block with one value per line (`value [note: '...']` allowed), then use `name` as the column type.
- Inside `Table`, `Enum` and `TableGroup` blocks, put each field, value or table name on its own line.
- Relationships: prefer the short form so referential actions can be recorded.
  - `>` many-to-one, `<` one-to-many, `-` one-to-one, `<>` many-to-many.
  - `Ref: posts.author_id > users.id [delete: cascade]`. Actions: `cascade`, `restrict`, `set null`, `set default`, `no action`.
  - Inline refs (`[ref: > users.id]`) cannot carry names or settings.
  - Only add a `Ref` for a real foreign key or an ORM relation that implies one. Do not guess relationships from column names alone; if you think one is missing, mention it to the user.
- Add a `Project` block with `database_type` when the database is known.
- Leave out ORM-only fields that have no column (Prisma relation fields, reverse relations).

## 3. Group and explain

- Put tables into `TableGroup`s by domain (accounts, billing, content ...). Each table belongs to at most one group. Base the groups on the code layout (modules, packages, bounded contexts) where possible.
- Add `Note`s that explain intent the schema cannot show: why a table exists, what a status means, soft-delete rules, units, ownership. Take this from code, comments, and docs. Do not write notes that only restate the column name or type.
  - Table note: `Note: 'text'` inside the table.
  - Group note: `Note: 'text'` inside the `TableGroup`.
  - Multi-line: `Note: '''...'''`.
- Keep the file in a stable order (groups in a sensible order, tables within them) so diffs stay small.

## 4. Validate

Check the file with the official DBML parser:

```sh
npx -y -p @dbml/cli dbml2sql schema.dbml -o /dev/null
```

- Success prints `Generated SQL dump file`.
- Failure prints `ERROR:` with `file(line,column)` and writes `dbml-error.log` in the current directory. The exit code is 0 in both cases, so read the output.
- Fix every error and run it again. Delete `dbml-error.log` afterwards.

If `npx` is unavailable, re-read the file against https://dbml.dbdiagram.io/docs and say that it was not machine-validated.

Then compare the result with the sources: every table, column, key, index and foreign key in the source should appear once, and nothing should appear that the source does not define.

## 5. Tell the user how to view it

Report what changed (tables added / removed / modified) and any mismatches you found. Then give viewing options without favoring a product:

- macOS: select `schema.dbml` in Finder and press Space, or run `qlmanage -p schema.dbml`. Both need a Quick Look extension that supports DBML.
- Any platform: paste the file into a DBML renderer such as https://dbdiagram.io.
