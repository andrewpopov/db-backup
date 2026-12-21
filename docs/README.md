# db-backup docs

Durable docs only. Release notes live in `CHANGELOG.md`; usage, every export and what each command deletes or overwrites are in the root `README.md`.

| Folder | What it holds | Default kind |
|---|---|---|
| [architecture/](./architecture/) | The rules an implementer must not break, each with its guard | architecture |

## Where does X go

- A rule the code must keep: `architecture/rules.md`.
- How to use an export, its defaults and what it throws: the root `README.md` (`## API`).
- What a command deletes or overwrites: the root `README.md` (`## What each command deletes or overwrites`).
- A plan or backlog: Cairn.
