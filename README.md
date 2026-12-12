# Word-Fall

A Flask web interface for submitting score entries to Wordwall leaderboards. The browser collects a name, score, completion time, activity ID, and template selection; the Python backend forwards the entry to Wordwall.

This is an independent educational project and is not affiliated with Wordwall. Use it only with activities you own or have permission to test. The third-party endpoint may change without notice.

![Word-Fall interface](demo.png)

## Run locally

Requires Python 3 with `venv` and `pip`.

```sh
git clone https://github.com/Obsivium/Word-Fall.git
cd Word-Fall
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open <http://127.0.0.1:5000>. On Windows, activate the environment with `.venv\Scripts\activate` instead.

Select a template, fill in the activity details, and submit. The browser converts seconds to milliseconds, calls `/api/addentry`, and redirects to the activity page. The local `OK` response does not confirm that Wordwall accepted the entry; the upstream response is printed in the server terminal.

## Project layout

- `app.py` — Flask routes and the submission endpoint.
- `addentry.py` — outgoing request to Wordwall's leaderboard endpoint.
- `templates/`, `js/`, `styles/` — interface and browser behavior.
- `json/`, `imgs/`, `fonts/` — interface data and assets.

The endpoint has no authentication or input validation. Keep the development server local. Dependencies are pinned to older versions in `requirements.txt` and should be reviewed before any deployment.

## License

[MIT](LICENSE).
