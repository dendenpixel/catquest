# CatQuest

A browser-based RPG dungeon crawler built with Flask and WebSockets. Fight enemies, earn gold, buy equipment from the shop, and climb to the top of the leaderboard alongside other players! Don't forget to chat with the other players and let them know how you're going, or simply ask them about their day! All in real time.

Built as a three-person university team project (2026).

## My contributions

This is my fork of the team repo, which three of us built together.

- **Commits:** 39 of the team's 159 commits are mine (38 as dendenpixel & 1 under a default local git name, same email), from `git log --author=dennisquek027@gmail.com --oneline | wc -l`.
- **Dungeon & battle system:** 1011 of 1335 lines across `static/js/dungeon.js` (748 of 823), `dungeon_sockets.py` (79 of 162), `static/css/dungeon.css` (133 of 195) & `templates/dungeon.html` (51 of 155).
- **Tests:** 293 of 432 lines, `tests/test_selenium.py` (225 of 276) & `tests/test_unit.py` (68 of 156).

The line counts come from running this on each file:

```sh
git blame -w --line-porcelain HEAD -- <file> | grep -c "^author-mail <dennisquek027@gmail.com>"
```

Shop, chat/sockets and models are the other two teammates' work.

---

## Common Issues

If something breaks during setup, jump to the fix:

- [Python not installed or wrong version](#python-not-installed)
- [Pip not found](#pip-not-found)
- [venv won't create on Linux/Mac](#venv-wont-create-on-linuxmac)
- [ModuleNotFoundError after installing requirements](#modulenotfounderror)
- [Port already in use](#port-already-in-use)

---

## Tech Stack

- **Backend:** Python / Flask + Flask-SocketIO
- **Database:** SQLite via Flask-SQLAlchemy + Flask-Migrate
- **Frontend:** Vanilla JS, HTML, CSS
- **Real-time:** WebSockets (Socket.IO)

---

### 1. Clone the repo
```bash
git clone https://github.com/dendenpixel/catquest
cd catquest
```

### 2. Create and activate a virtual environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

**Windows:**
```bash
pip install -r static\more\requirements.txt
```

**Mac/Linux:**
```bash
pip install -r static/more/requirements.txt
```

### 4. Set a secret key

CatQuest uses Flask sessions, so each local setup needs its own secret key.

**Windows PowerShell:**
```powershell
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
```

**Mac/Linux:**
```bash
export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
```

### 5. Set up the database (first time only)

**Windows:**
```bash
python create_db.py
```

**Mac/Linux:**
```bash
python3 create_db.py
```

### 6. Run the app

**Windows:**
```bash
python app.py
```

**Mac/Linux:**
```bash
python3 app.py
```

Then open on your default browser at: **http://127.0.0.1:5000**

---

## Full Setup (copy-paste, first time)

**Windows:**
```bash
git clone https://github.com/dendenpixel/catquest
cd catquest
python -m venv venv
venv\Scripts\activate
pip install -r static\more\requirements.txt
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
python create_db.py
python app.py
```

**Mac/Linux:**
```bash
git clone https://github.com/dendenpixel/catquest
cd catquest
python3 -m venv venv
source venv/bin/activate
pip install -r static/more/requirements.txt
export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
python3 create_db.py
python3 app.py
```

---

## After the first setup

If you've already run `create_db.py` before, just do:

**Windows:**
```bash
venv\Scripts\activate
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
python app.py
```

**Mac/Linux:**
```bash
source venv/bin/activate
export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
python app.py
```

---

## File Structure (quick reference)

```
catquest/
├── app.py              # Entry point — run this to start the server
├── create_db.py        # Run once to create and seed the database
├── models.py           # Database models (User, Monster, Item, etc.)
├── routes.py           # Page routes (login, main, dungeon, shop)
├── serverstuff.py      # Shared Flask/SocketIO/DB instances
├── sockets.py          # General socket events (chat, connections)
├── dungeon_sockets.py  # Dungeon-specific socket events (combat, gold, XP)
├── shop_sockets.py     # Shop socket events + item seeding
├── loginmgmt.py        # Login/logout socket logic
├── user_handling.py    # User stat helpers
├── tests/              # unit and selenium test files
├── templates/          # HTML templates
└── static/             # CSS, JS, images, fonts
```

---

## Running Tests

```bash
python -m unittest tests.test_unit
python -m unittest tests.test_selenium
```

The Selenium tests run headless by default. To watch them drive a real Chrome window, set `SHOW_BROWSER=1` first:

**Windows (cmd):**
```bash
set SHOW_BROWSER=1
python -m unittest tests.test_selenium
```

**Windows (PowerShell):**
```powershell
$env:SHOW_BROWSER = "1"
python -m unittest tests.test_selenium
```

**Mac/Linux:**
```bash
SHOW_BROWSER=1 python3 -m unittest tests.test_selenium
```

---

## Troubleshooting

### Python not installed

Check if Python is installed:
```bash
python --version    # Windows
python3 --version   # Mac/Linux
```

You need Python 3.10+. Download from https://www.python.org/downloads/

> **Windows:** During install, tick **"Add Python to PATH"** or the `python` command won't work in terminal.

---

### pip not found

**Linux/Ubuntu:**
```bash
sudo apt install python3-pip
```

**Mac:**
```bash
brew install python
```

pip comes bundled with Python on Windows — if it's missing, reinstall Python.

---

### venv won't create on Linux/Mac

If you see `ensurepip is not available`:
```bash
sudo apt install python3.12-venv
```

Then retry:
```bash
python3 -m venv venv
source venv/bin/activate
```

---

### ModuleNotFoundError

If you get `No module named 'flask_socketio'` or similar after installing requirements, run:
```bash
pip install flask-socketio flask-sqlalchemy flask-migrate
```

Then retry `python create_db.py`.

---

### Port already in use

If you see `Address already in use` on port 5000:

**Mac** — port 5000 is used by AirPlay by default. Disable it in System Settings → General → AirDrop & Handoff, or change the port in `app.py`:
```python
socketio.run(app, debug=True, port=5001)
```

**Windows/Linux** — another process is on 5000. Either kill it or change the port as above.
---

## Maintenance note (26 Nov 2026)

I came back to this six months after we submitted it & a clean clone wouldn't start, so I fixed the two things below, added one switch to the tests and left everything else exactly as it was on 17 May 2026.

- `static/more/requirements.txt` was an empty file. Two of us edited it on the last day (I added Flask-WTF, Robert added better-profanity) and the merge left it blank, so I rebuilt it from those two versions in the git history with the same pinned versions we used back then.
- Two f-strings in `dungeon_sockets.py` (the `defeated_monster` & `left_dungeon` handlers) had double quotes nested inside double quotes, which only Python 3.12 and newer accepts. The inner quotes are single quotes now, the behaviour is the same and it runs on 3.10 and up like the setup steps say.
- The Selenium tests have one new switch. They still run headless by default, but with `SHOW_BROWSER=1` set they open a real Chrome window so the run can be watched.

No game logic or styling changed, and the tests check exactly what they checked before.
