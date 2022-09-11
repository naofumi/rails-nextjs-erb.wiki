1. Clone the git repository and run `docker compose up` from the project directory (assuming that you have docker installed on your machine).
1. From a separate terminal tab in the same project directory, run `docker compose exec web bin/rails db:prepare db:fixtures:load` to load the data for the demo application.

Access http://localhost:3000 to view the demo application. Login with User credentials which are available on `test/fixtures/users.yml`. For example, login with email: sazae@example.com password: hoge1234

To run the tailwind server (only necessary if you are editing classes inside the ERB files), also run `docker compose exec web bin/rails tailwindcss:watch` -- This will watch your ERB files and rebuild Tailwind CSS on changes. On the Next.js side, Tailwind CSS rebuilding is taken care for you but the `next dev` command which is run automatically so you have no extra work to do.
