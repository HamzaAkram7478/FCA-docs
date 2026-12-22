# 2. Database

## Goal

Run Postgres on its own virtual machine, reachable only from the app sub-net.

## What was built

- `db-vm` runs the official **Postgres Docker image**.
- The app virtual machines connect with a connection string kept in a `.env` file on each virtual machine. The file is **never committed** to Git.

## Example commands

These are typical commands. Replace the placeholders with your own values and keep real passwords out of the repository.

```bash
# on db-vm
docker run -d --name pg --restart unless-stopped \
  -e POSTGRES_PASSWORD='<choose-a-strong-password>' \
  -e POSTGRES_DB=appdb \
  -p 5432:5432 -v pgdata:/var/lib/postgresql/data \
  postgres:16
```

Connection string used by the back end (in `.env` on each app virtual machine):

```
DATABASE_URL=postgres://postgres:<your-password>@<db-vm-private-ip>:5432/appdb
```

## Security notes

- Allow the Postgres port in the database NSG **only from the app sub-net**.
- Use a private IP address for the connection, not a public one.
- `.env` has permissions `600` and is listed in `.gitignore`.
