# dbml-agent-skill

An agent skill that generates and maintains `schema.dbml`, a [DBML](https://dbml.dbdiagram.io/docs) description of your database, from the schema sources your project already has: migrations, Prisma schema, SQL DDL, or ORM models.

The skill tells the agent to:

1. Find the schema source of truth (migrations first).
2. Write or update `schema.dbml` with database names, types, keys, indexes, enums and foreign keys.
3. Group tables by domain with `TableGroup` and explain intent with `Note`.
4. Validate the file with the official DBML parser (`@dbml/cli`).
5. Report what changed and how to view the diagram.

It works with Claude Code and with other agents that read `SKILL.md` files. For agents that use `AGENTS.md` or Cursor rules, copy-paste snippets are included.

## Install

### Claude Code (plugin)

```text
/plugin marketplace add nitaking/dbml-agent-skill
/plugin install dbml-schema@dbml-agent-skill
```

### Claude Code (manual)

Copy the skill directory to one of the skill locations:

```sh
# For all your projects
cp -R skills/dbml-schema ~/.claude/skills/

# For one project (commit it so your team gets it too)
cp -R skills/dbml-schema .claude/skills/
```

### Other agents (skills CLI)

```sh
npx skills add nitaking/dbml-agent-skill
```

### AGENTS.md / Cursor

- Append [`snippets/AGENTS.md`](snippets/AGENTS.md) to your project's `AGENTS.md`.
- Copy [`snippets/.cursor/rules/dbml.mdc`](snippets/.cursor/rules/dbml.mdc) to `.cursor/rules/dbml.mdc` in your project.

## Usage

Ask the agent in plain language, for example:

- "Create a schema.dbml for this project."
- "I added a migration. Update schema.dbml."
- "Draw an ER diagram of the database."

Claude Code loads the skill automatically when the request matches. You can also run it directly with `/dbml-schema` (manual install) or `/dbml-schema:dbml-schema` (plugin install).

Validation needs Node.js for `npx`. Without it, the agent checks the syntax by hand and says so.

## Example

[`examples/prisma-blog/`](examples/prisma-blog/) contains a small Prisma schema and the `schema.dbml` the skill is expected to produce from it. A shortened excerpt:

```dbml
Table posts {
  id integer [pk, increment]
  title text [not null]
  author_id integer [not null]
  published_at timestamp [note: 'NULL until the post is published']

  indexes {
    (author_id, published_at)
  }
}

Ref: posts.author_id > users.id

TableGroup content {
  posts
  comments
  tags
  post_tags

  Note: 'Everything a user publishes.'
}
```

Check it yourself:

```sh
npx -y -p @dbml/cli dbml2sql examples/prisma-blog/schema.dbml -o /dev/null
```

## Viewing the diagram

`schema.dbml` is plain text, so any DBML renderer works:

- [dbdiagram.io](https://dbdiagram.io): paste the file into the editor.
- macOS Quick Look: select the file in Finder and press Space, or run `qlmanage -p schema.dbml`. This needs a Quick Look extension that supports DBML.
- [DBML Viewer](https://macdbmlviewer.com/?utm_source=dbml-agent-skill): a macOS app with a DBML Quick Look extension, made by the author of this skill.

## License

[MIT](LICENSE)
