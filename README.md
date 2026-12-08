# Practice Arena

Practice Arena is a FastAPI backend for discovering practice problems by topic. A user registers, chooses categories such as DSA or System Design, and requests a randomized feed of problems that match those interests. PostgreSQL stores the problem catalog, preferences, login sessions, and each user's problem history.

## Run locally

Use Python 3.12 and a running PostgreSQL instance. From the repository root, create a virtual environment and install the pinned dependencies.

```sh
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in PowerShell. Then run `python -m pip install -r requirements.txt`.

1. Create a PostgreSQL database named `practice_arena`. The role used by the app needs permission to create tables in it.
2. Set `DATABASE_URL` in [app/db/session.py](app/db/session.py) to your local connection string, using the form `postgresql://USER:PASSWORD@localhost:5432/practice_arena`. Set a private, randomly generated `SECRET_KEY` in [app/utils/jwt.py](app/utils/jwt.py) for signing access tokens. Keep local credentials out of commits.
3. Start the API from the repository root. SQLAlchemy creates the tables at startup.

   ```sh
   python -m uvicorn app.main:app --reload
   ```

4. Open [the status endpoint](http://127.0.0.1:8000/) to check for `{"status":"API Running"}`. In a second terminal with the same environment active, run the seed command **once per fresh database**.

   ```sh
   python -m app.db.seed
   ```

The seed inserts DSA, System Design, Python, Databases, and Backend. Running it again inserts another copy of each category.

## Try the problem feed

A freshly seeded database contains categories only. To try the feed with one problem, run this SQL once in the `practice_arena` database after seeding. It creates an easy problem and links it to the Python category.

```sql
WITH new_problem AS (
    INSERT INTO problems (title, description, difficulty, is_active)
    VALUES ('Count words', 'Return the number of words in a string.', 'easy', TRUE)
    RETURNING id
)
INSERT INTO problem_categories (problem_id, category_id)
SELECT new_problem.id, categories.id
FROM new_problem CROSS JOIN categories
WHERE categories.name = 'Python';
```

Open [Swagger UI](http://127.0.0.1:8000/docs) and use **Try it out** to make the following requests.

1. Register with `POST /auth/register` using a name, email, and password. Send the same email and password to `POST /auth/login`.
2. Copy the returned `access_token` into Swagger's **Authorize** dialog. For other HTTP clients, send the header `Authorization: Bearer <access_token>`.
3. Call `GET /preferences/categories` and find the ID for Python. Send it to `PUT /preferences/` as a JSON array in the `category_ids` field, for example `{"category_ids":[3]}` if Python has ID 3. Each save replaces the user's entire selection.
4. Call `GET /problems/feed?difficulty=easy&limit=5`. With the sample data above, the result includes **Count words** with its ID, description, and difficulty.

The feed returns each matching active problem at most once per response, even if it belongs to several selected categories. The first time a user receives a problem, the service records it as `served`. It can appear again until its status is `solved`. An empty selection or no eligible matches yields `[]`.

## API reference

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/` | Public | Check API status. |
| POST | `/auth/register` | Public | Create an account with `name`, `email`, and `password`. |
| POST | `/auth/login` | Public | Exchange email and password for a 15-minute access token and a 7-day refresh token. |
| POST | `/auth/refresh` | Refresh token in JSON body | Exchange `{"refresh_token":"..."}` for a new access token. |
| GET | `/preferences/categories` | Public | List active categories and their IDs. |
| GET | `/preferences/` | Bearer token | Read the user's selected categories. |
| POST or PUT | `/preferences/` | Bearer token | Replace the selection with the supplied `category_ids`. |
| GET | `/problems/feed` | Bearer token | Get a randomized feed. Optional filters are `difficulty` (`easy`, `medium`, or `hard`) and `limit` (default 10). |

## Code layout

[app/main.py](app/main.py) initializes the tables and registers the routers. [app/routers](app/routers) defines the HTTP endpoints, [app/schemas](app/schemas) defines request and response shapes, and [app/services](app/services) implements authentication, preference replacement, and feed selection. [app/models](app/models) contains the SQLAlchemy models, [app/db](app/db) contains database setup and seeding, and [app/utils](app/utils) contains password and token helpers.
