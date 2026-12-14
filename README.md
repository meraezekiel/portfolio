# John Louie Antoque: portfolio

My personal portfolio site: a bento-grid layout with my projects, work experience, services and skills, a resume download and a contact section.

**Live:** https://johnlouieantoque.vercel.app

![Portfolio home](docs/images/screenshot.png)

## Features

- Bento-grid home with one tile per section: Projects, About, Skillset, Experience, Services, Highlights, Contact
- Each section opens as its own full view; the layout fills wide screens and stacks on phones
- Featured projects with real screenshots, and a work-experience timeline
- Light and dark mode
- Resume download, and email buttons that copy the address when there's no mail app
- Smooth scrolling (Lenis)
- A unique-visitor counter in the "Available for work" pill, backed by Supabase. It stores only a random browser id: the table has row level security on with no policies, and the only way in is one database function

## Stack

| Part | Tech |
|---|---|
| App | React 18, Create React App, React Router |
| UI | MUI, SCSS modules |
| State | Redux Toolkit |
| Backend | Supabase (Postgres function for the visitor counter) |
| Hosting | Vercel |

## Run it

```bash
npm install
npm start          # http://localhost:3000
npm run build
```

The visitor counter needs a Supabase project: run [supabase/visitor-counter.sql](supabase/visitor-counter.sql) once in its SQL editor, then set `REACT_APP_SUPABASE_URL` and `REACT_APP_SUPABASE_ANON_KEY` in `.env`.
