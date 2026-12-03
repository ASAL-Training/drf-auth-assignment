# DRF Auth Assignment

This is a small REST API I built with Django and Django REST Framework for the auth assignment.
You can sign up, log in to get a token, view and edit your own profile, and post announcements
that every logged-in user can read.

## Getting it running

You'll need Python 3.10 or newer. From the project folder:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```


The API will be at `http://127.0.0.1:8000/api/`.

## How auth works

I used DRF's token authentication. When you log in you get back a token, and for any
endpoint that needs you to be logged in, you send it in the `Authorization` header like this:

```
Authorization: Token <your token>
```

You keep the same token every time you log in, so you can save it and reuse it.

## Endpoints

| Method | URL | Login needed? | What it does |
|---|---|---|---|
| POST | `/api/register/` | No | Create an account with `username`, `email` and `password` |
| POST | `/api/login/` | No | Log in with `username` and `password` and get your token back |
| GET | `/api/profile/` | Yes | See your profile |
| PATCH | `/api/profile/` | Yes | Update your `bio` and/or `avatar_url` |
| GET | `/api/announcements/` | Yes | See all announcements |
| POST | `/api/announcements/` | Yes | Post an announcement with a `title` and `content` |

A few things to know:

- Each email can only be used for one account.
- Every new account gets an empty profile automatically, so `/api/profile/` works right after signing up.
- You can only see and edit **your own** profile. There's no way to change someone else's.
- You don't pick the author when you post an announcement. It's set to whoever is logged in.

