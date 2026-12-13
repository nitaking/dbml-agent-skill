## Database schema (DBML)

`schema.dbml` documents the database in DBML (https://dbml.dbdiagram.io/docs). Keep it in sync with the real schema.

- Source of truth: migrations first, then declarative schema files (Prisma, SQL DDL), then ORM models. Never invent tables, columns or relationships.
- Use database names (after `@map` / `@@map` / `db_table`) and database column types.
- Record foreign keys with short-form refs, e.g. `Ref: posts.author_id > users.id [delete: cascade]`. Only for real foreign keys or ORM relations.
- Group tables by domain with `TableGroup`, and use `Note` to explain intent the schema cannot show.
- Put each column, enum value and group member on its own line.
- After editing, validate: `npx -y -p @dbml/cli dbml2sql schema.dbml -o /dev/null`. Output containing `ERROR:` means invalid (the exit code is 0 either way). Delete `dbml-error.log` afterwards.
- When the schema changes (new migration, model edit), update `schema.dbml` in the same change.
