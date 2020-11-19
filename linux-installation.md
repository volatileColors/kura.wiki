## Requirements

* Python (Version > 3.6)
* Postgresql
* ElasticSearch (Optional)
* Git
* `virtualenv` package to create virtual environment (optional but recommended)

## Installation Steps

1. Fork this project by clicking the fork button.
2. Clone the repo `git clone your-forked-repo-url-here`
3. (Optional, if you want to get latest commits from the origin project) Open the `kura` directory and run `git remote add upstream https://github.com/volatileColors/kura.git`.

## Configuration

### Installing packages

1. If you have installed `virtualenv` setup a virtual environment and activate it.
2. Run `pip3 install -r requirements.txt` to install the required packages.

### Environment variables

1. Set these environment variables.

| Key | Value | Required |
|:--|:--|:--|
| SECRET_KEY | `any-32-chars-length-random-string` | Required |
| SQLALCHEMY_DATABASE_URI | sqlite:///database.db | Required |
| MAIL_SERVER | smtp.googlemail.com | Optional |
| MAIL_PORT | 587 | Optional |
| EMAIL_USER | `your-email-address` | Optional |
| EMAIL_PASS | `your-email-password ` | Optional |
| ELASTICSEARCH_URL | `elasticsearch-url` | Optional |
| REDIS_URL | `redis-queue-url` | Optional |

### Initialize database

1. Run `flask db init` to create flask-migrate directory.
2. Run `flask db migrate` to generate a initial migrate.
3. Run `flask db upgrade` to apply migrations to database.

## Running the website

1. Make sure you are in the `kura` directory and port `5000` is not used.
2. Run `python run.py` to start the server.
3. Visit `http://localhost:5000` on any browser

