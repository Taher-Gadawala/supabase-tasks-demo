# Supabase Tasks Demo

A simple web page that reads tasks from a Supabase (PostgreSQL) database and displays them.

**Live demo:** https://taher-gadawala.github.io/supabase-tasks-demo/

## What it does
- Connects to Supabase using the supabase-js client
- Reads rows from a `tasks` table (`select("*")`)
- Shows each task and whether it is done

## Tech
- HTML, JavaScript
- Supabase (PostgreSQL, Row Level Security with a read policy)
- Hosted on GitHub Pages

## Next steps
- Add a form to create tasks
- Mark tasks as done
