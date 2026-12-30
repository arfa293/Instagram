# Instagram Social App — Backend

A Django REST Framework API for a small social networking application. The project includes account registration and token login, user profiles, posts, a followed-users feed, follow relationships, likes, and comments.

## Tech stack

- Python and Django
- Django REST Framework
- SQLite for local development
- Pillow for uploaded images
- django-cors-headers for local React development

## Features

- Register with email, username, password confirmation, optional bio and profile picture
- Log in with email and password; receive a DRF token
- Create and delete your own posts
- View your profile and posts
- Update bio, username, and profile picture
- Discover users and view public profiles
- Follow/unfollow users; list followers and following
- View posts from followed users
- Create and list comments; create likes

## Project setup

Run these commands from the repository root. The dependency file and `.env.example` are at the repository root; Django's `manage.py` is inside `insta_pro/`:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd insta_pro
Copy-Item ..\.env.example .env
```

Open `.env` and replace `DJANGO_SECRET_KEY` with a newly generated secret before using the project beyond local development.

Apply migrations and start the server:

```powershell
python manage.py migrate
python manage.py runserver
```

The API is available at `http://127.0.0.1:8000/api/`. The public profile endpoint is `http://127.0.0.1:8000/api/user/{username}/`.

## Main API routes

| Method | Route | Purpose | Access |
|---|---|---|---|
| POST | `register/` | Create an account | Public |
| POST | `login/` | Obtain an authentication token | Public |
| GET | `profile/` | Get the signed-in user's profile | Token |
| POST | `create-post/` | Create a post | Token |
| GET | `posts/` | List the signed-in user's posts | Token |
| PUT | `update-bio/` | Update bio | Token |
| PUT | `update-username/` | Update username | Token |
| PUT | `update-profile-pic/` | Update profile picture | Token |
| DELETE | `delete-post/{post_id}/` | Delete own post | Token |
| POST | `follow/{username}/` | Toggle follow/unfollow | Token |
| GET | `other-users/` | List other users | Token |
| GET | `followers/` | List followers | Token |
| GET | `following/` | List followed users | Token |
| GET | `user/{username}/` | View a public user profile | Public |
| GET | `feed/` | Get posts from followed users | Token |
| POST | `like/` | Create a like | Token |
| POST | `comments/` | Add a comment | Token |
| GET | `comments/{post_id}/` | List comments for a post | Token |

For protected endpoints, send the header:

```
Authorization: Token <your-token>
```

## Configuration and security

- Local settings are loaded from `.env`; never commit the real `.env` file.
- Set a new `DJANGO_SECRET_KEY` in your environment. A secret key was previously committed publicly, so replacing it in settings does not erase it from Git history; rotate it.
- Set `DJANGO_DEBUG=False`, configure `DJANGO_ALLOWED_HOSTS`, and set `CORS_ALLOW_ALL_ORIGINS=False` with explicit `CORS_ALLOWED_ORIGINS` before deployment.
- SQLite and uploaded media are for local development. Back up any data before changing or removing them.
- The repository currently has only the default placeholder Django test module; automated API tests still need to be written.

## Notes

The Django project is in `insta_pro/`; run management commands from that directory.
