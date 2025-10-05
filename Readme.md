# Roadmap

First things first, you need to duplicate the `.env.example` and rename the copy to `.env`. Now you can follow to the next steps:

- to install dependencies and class autoloading run:

```sh
docker run --rm -t \
  -v $(pwd):/app \
  -v $(pwd)/vendor:/app/vendor \
  -w /app composer:latest \
  sh -c "git config --global --add safe.directory /app && composer install --no-interaction --prefer-dist --optimize-autoloader"
```

- to live the application run:

```sh
docker compose up
```

- to access the aplication go to:

<http://localhost>
