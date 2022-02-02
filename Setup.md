# Installation instructions

---

**Note:** See [Contributing.md][contributing] for full instructions

---

1. Install or make sure [docker][docker-install] and [docker-compose][docker-compose-install] are installed on your computer

```
    docker -v
    docker-compose -v
```

2. Clone this repo and change to the project root directory

```
    git clone https://github.com/hackforla/peopledepot.git
    cd peopledepot
```

3. Create .env.dev from .env.dev-sample

```
    cp .env.dev-sample .env.dev
```

4. Build the image and run the containers

```
    docker-compose up --build
```

5. In another terminal, run migrations

```
    docker-compose exec web python manage.py migrate
```

6. Create a super user for logging into the web admin interface

```
    docker-compose exec web python manage.py createsuperuser
```

7. Browse to the web admin interface at `http://localhost:8000/admin/`

<!-- References section -->

[contributing]: ./docs/contributing.md
[docker-install]: https://docs.docker.com/get-docker/
[docker-compose-install]: https://docs.docker.com/compose/install/
