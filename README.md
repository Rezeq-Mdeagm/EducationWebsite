# Education Website

A kindergarten website built with Django. Teachers run a kindergarten online, parents register and follow their kids, and kids watch lessons, read stories, solve homework and play games.

![Animals memory game with one card turned over](docs/images/memory.png)

## Screenshots

Taken from the running site with demo accounts.

| Kid: games | Kid: homework |
| --- | --- |
| ![Animal and number memory games](docs/images/games.png) | ![A homework ready to solve](docs/images/kidhw.png) |

| Parent: my kids | Teacher: homework |
| --- | --- |
| ![Table of a parent's kids](docs/images/parent.png) | ![Table of the teacher's homework](docs/images/homework.png) |

## Features

- **Teachers:** create a kindergarten, post on the message board, add lessons, stories, music and homework, and see the kids in it.
- **Parents:** add kids, register them to a kindergarten or change it, follow their progress, and contact the teacher.
- **Kids:** lessons, stories, music, homework, and memory games with animals and numbers.
- **Chat** between users, using Django Channels.

## Built with

Python, Django 3.2, Django Channels, Redis, SQLite and Bootstrap. Docker and Jenkins files are included.

## Run it

You need Python 3.8 and a Redis server on port 6379 (for chat).

```bash
cd educationweb
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Account emails need your own mail account: set `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` as environment variables. Set `DJANGO_SECRET_KEY` too if you put the site online. The repo has no database or uploaded media, so you start with an empty site.

Then open http://127.0.0.1:8000. Some templates use Windows-style paths for static files, so on Linux and macOS part of the styling and the games may not load.

Run the tests with `python manage.py test`.

## Team

A group project.
