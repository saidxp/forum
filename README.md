# Forum — Go Templates and SQLite

A discussion forum where **Go renders the HTML on the server**. Guests can browse posts by category and read comments. Signed-in members can publish posts, comment, like or dislike posts and comments, and filter the feed to posts they wrote or liked. There is no separate frontend build.

## Run locally

Install Go 1.24.2 or newer, Make, and a C compiler such as GCC for the SQLite driver. With CGO enabled, run this from the repository root:

```sh
make local
```

Open [localhost:8080](http://localhost:8080). On first run, the server creates `requirements/project/database/forum.db` from the [SQLite schema](requirements/project/database/schema.sql). Stop it with `Ctrl+C`; posts stay in the database.

## How a page is served

1. A visitor opens the feed. The [Go handler](requirements/project/internal/handler/root.go) reads the category and page number from the URL and asks SQLite for the matching posts.
2. Go passes those posts and the visitor’s sign-in state to [the feed template](requirements/project/templates/index.html). The browser receives a complete HTML page, not a JSON response to assemble.
3. When a member submits a comment or reaction, a [protected route](requirements/project/internal/service/server.go) handles the write. Guests can read the discussion without an account.

To try both views, publish a post while signed in, then open it in a private window and read it as a guest.
