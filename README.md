#a Reddit-style community forum

A community discussion platform built with Django: users create or join topic-based
communities, submit text/link/image posts, reply in nested comment threads, and upvote
or downvote content. Built as a course project demonstrating CRUD, authentication,
authorization, registration, and error handling in Django.

## Features

- **Communities** — create a community, browse/search all communities, join or leave one
- **Posts** — submit text, link, or image posts to a community; edit or delete your own
- **Nested comments** — reply to a post or to another comment, recursively, with delete
  for your own comments
- **Voting** — upvote/downvote posts and comments (AJAX, with a working fallback if
  JavaScript is disabled), karma calculated from votes received
- **Auth** — sign up, log in, log out, per-user profile pages with bio/avatar
- **Authorization** — only an author can edit/delete their own post or comment; everything
  else is enforced server-side, not just hidden in the UI
- **Sorting & pagination** — sort by new or top (score), paginated everywhere
- **Custom error pages** — 404, 403, and 500 all render in the site's own style instead of
  Django's default debug pages
- **Responsive design** — usable from a phone up to a desktop, single design system

## Tech stack

Django 6.0, SQLite for local development (Postgres-ready for deployment via
`DATABASE_URL`), server-rendered templates (no separate frontend framework),
vanilla JavaScript for the voting AJAX, Gunicorn + WhiteNoise for production serving.

## Project structure

```
forumsite/        — project settings, root URLconf, WSGI entrypoint
forum/            — core app: Community, Post, Comment, Vote models + views/templates
accounts/         — Profile model, signup/login/profile views, auto-create-profile signal
templates/        — shared base template, per-app templates, reusable includes
static/css/       — single stylesheet, design tokens at the top
```
