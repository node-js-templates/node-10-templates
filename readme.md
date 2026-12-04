# The Template Task: Todo list

Create a todo list with EJS templates.

The page shows a "To-Do List" heading, a text field, and an Add button. Each submitted task appears in the list with a checkbox and a Delete button. Checking the box marks the task done and strikes the text through. Unchecking the box removes the strikethrough. Tasks live in server memory: reloading the page shows the same tasks and the same done states, until the process stops.

## Setup

Use Node.js 18 or newer. `ejs` and `express-ejs-layouts` are not installed yet.

```bash
npm install
npm install ejs express-ejs-layouts
node app.js
```

The server listens on the `PORT` environment variable. When `PORT` is not set, it listens on port 3000.

Run the tests with:

```bash
npm test
```

The tests start the app themselves on port 3001. Stop a server you started by hand before running them.

## Server

Start the server in `app.js`.

- Read the port from `PORT`, and fall back to `3000`.
- Export the HTTP server as the module export: `module.exports = server`. The tests call `close()` on this value.
- Parse form bodies with `express.urlencoded({ extended: true })`.
- Set EJS as the view engine and the `views` directory as the views path.
- Connect [express-ejs-layouts](https://www.npmjs.com/package/express-ejs-layouts) and render every page inside `views/layout.ejs`. Print the page content in the layout with `<%- body %>`.
- `views/layout.ejs` loads the stylesheet from `/public/styles.css`. Mount the `public` directory at `/public` so that URL serves `public/styles.css`.

Store tasks in the `tasks` array already declared in `app.js`. One process is enough: the tests reload the page against that same server and expect the list to still be there.

## Routes

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/` | Render `views/pages/index.ejs` with the current tasks. |
| POST | `/add` | Read the `task` field, append a new task that is not done, then redirect to `/`. |
| POST | `/delete/:index` | Remove the task at that index, then redirect to `/`. |
| POST | `/toggle/:index` | Flip the done state of the task at that index, then redirect to `/`. |

## Template

`views/pages/index.ejs` already has the add form and one example list item. Replace that example with one rendered item per task. The comments in the file describe the same markup.

For the task at `index`:

- The row is an `li` with the class `task-list-container`.
- The checkbox reflects the task status. Put it in its own form that posts to `/toggle/<index>` and submits when the value changes (`onchange="this.form.submit()"`). The tests click this checkbox, then reload the page.
- The text sits in a `span`. Its id is `taskText` plus the index: `taskText0`, `taskText1`, and so on. A done task also has the class `done` on that span. The stylesheet uses `.done` for the strikethrough.
- Delete stays a `button` with the class `delete-button`, inside a form that posts to `/delete/<index>` (`/delete/0`, `/delete/1`, ...).

Render the index from the current array position. After a deletion the remaining tasks take the new positions, so the first task left on the page is `taskText0`.

## Styles

`public/styles.css` is ready to use. Serving it at the path linked from the layout is the whole styling task.

## Autograding

Classroom runs these tests on every push. The workflow run GitHub starts when it creates a repository from this template is skipped. Grading starts from the next push.
