# gautambaghel.github.io

Personal portfolio website for Gautam Baghel - Staff AI Product Specialist at LaunchDarkly (previously Terraform at HashiCorp).

## Features

- Modern dark theme with gradient accents
- Blog section with category filtering and markdown support
- Accessible blog reader with font controls and high contrast mode
- Fully responsive design

## Tech Stack

- Vanilla HTML, CSS, JavaScript
- Flask for admin authentication and traffic logging
- SQLite for request and login audit storage
- No frontend build process required

## Local Development

Install the Python dependencies:

```bash
python3 -m pip install -r requirements.txt
python3 -m pip install --user gunicorn
```

Set the admin credentials and a Flask secret key before starting the server:

```bash
export ADMIN_USERNAME="admin"
export ADMIN_PASSWORD="change-me"
export FLASK_SECRET_KEY="replace-this-with-a-long-random-string"
```

Run the app on port `8888`:

```bash
python3 app.py
```

Then visit:

- `http://localhost:8888/` for the public site
- `http://localhost:8888/login` for the admin login

## Database

The application creates a SQLite database automatically at `instance/site.db` on first run.

It stores:

- the admin user
- traffic logs for incoming requests
- login success and failure audit events

## Deployment

The site runs as the `gautam-site` container in the
[home-server](https://github.com/gautambaghel/home-server) compose stack (port `8888`),
checked out at `personal/gautam-site`. Rebuild and recreate:

```bash
cd /home/gautam/server
scripts/with_jellyfin_key.sh python3 scripts/server.py compose -- build gautam-site
scripts/with_jellyfin_key.sh python3 scripts/server.py compose -- up -d --no-deps --force-recreate gautam-site
docker logs -f gautam-site
```

## Admin Credential Rotation

Credentials live in Vault (`secret/server/root/GAUTAM_SITE_ADMIN_PASSWORD`).
Rotate with `scripts/rotate_secrets.sh site-admin` in home-server. With
`ADMIN_SYNC_PASSWORD=true`, the app re-hashes the new password into SQLite on startup.

## License

See [LICENSE](LICENSE) for details.
