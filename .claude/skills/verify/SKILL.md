---
name: verify
description: Run the unit tests and drive the Venmo-like Flask API against a fresh SQLite database. Use to prove a change to this repo works.
---

# Verify

Start at the repo root. Needs `uv`, `curl` and free port 8000. It runs on a temp copy without the committed `venmo.db`; re-copy after editing.

```bash
rm -rf /tmp/venmo && mkdir -p /tmp/venmo
cp app.py db.py test.py requirements.txt /tmp/venmo/
cd /tmp/venmo
uv venv -q -p 3.10 .venv && uv pip install -q -p .venv -r requirements.txt
export PASSWORD_SALT=throwaway NUMBER_OF_ITERATIONS=1000
unset SENDGRID_API_KEY
.venv/bin/python test.py

HTTPS_PROXY=http://127.0.0.1:9 .venv/bin/python app.py > api.log 2>&1 &
API=$!
until curl -sf localhost:8000/api/users/ >/dev/null; do sleep 1; done
post() { curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' "localhost:8000/api/$1" -d "$2"; }

post users/ '{"name":"A","username":"a","password":"pa","balance":100,"email":"a@example.com"}'
post users/ '{"name":"B","username":"b","password":"pb","email":"b@example.com"}'
post users/1/friends/2/ '{}'
post transactions/ '{"sender_id":1,"receiver_id":2,"amount":30,"message":"lunch"}'
post transactions/1/ '{"accepted":true,"password":"pa"}'
post users/1/ '{"password":"pa"}'
post users/2/ '{"password":"pb"}'
```

Expect 5 passing tests, balances of 70 and 30, and the transaction accepted. The blocked proxy makes the SendGrid call fail into `api.log` instead of leaving the machine; real email is not covered. Then call the route you changed.

```bash
pkill -P $API; kill $API
```
