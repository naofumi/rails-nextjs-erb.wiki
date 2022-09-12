The current project employs a BFF (Back-end for Front-end) architecture involving multiple servers. To run this in development, we use Docker.

Read the `docker-compose.yml` file for details.

1. **db:** The Postgres database used by the back-end Rails application.
1. **web:** The Rails application -- this is run in development mode.
1. **next:** The Next.js server -- this is also running in development mode with `next dev`.
