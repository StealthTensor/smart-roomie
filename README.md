# Smart Roomie

A student project: a hostel room application form, and an admin page that puts the applicants into room groups and shows how well each group fits.

<p align="center">
  <img src="docs/img/groups.webp" width="780" alt="Two room groups on the admin page. Each has the names, the room type, a total score and four bars for habits, social life, conflict and interests.">
  <br><sub>A real run with 75 students from the test data script. The names are made up.</sub>
</p>

## What it does

- **Application form:** contact details, AC or non-AC, a room for 2, 3 or 4, and ten questions answered from 1 to 5, such as sleep, tidiness and noise.
- **Admin page:** lists the applications, deletes them, makes the groups, and filters them by room size, AC and gender.
- **Score:** compares the answers of everyone in a group. Habits count for 50%, social life 25%, handling conflict 20% and interests 5%.
- **Test data:** a script fills the database with 75 made-up students.

## How it works

- [`main.py`](backend/app/main.py) is the API, written with FastAPI.
- [`matching.py`](backend/app/matching.py) makes the groups and the scores. It uses cosine similarity, which measures how closely two lists of answers point the same way.
- [`database.py`](backend/app/database.py) keeps the applications in one SQLite file.
- [`index.html`](frontend/index.html) and [`admin.html`](frontend/admin.html) are plain HTML and JavaScript.

## Run it

You need Python 3. I used 3.13 on Linux.

```bash
git clone https://github.com/StealthTensor/smart-roomie.git
cd smart-roomie
python3 -m venv venv && source venv/bin/activate
pip install -r backend/app/requirements.txt
cd backend && uvicorn app.main:app --port 8000
```

In a second terminal, from the `smart-roomie` folder:

```bash
source venv/bin/activate
python generate-test-data.py
cd frontend && python3 -m http.server 5500
```

Then open `http://localhost:5500` for the form and `http://localhost:5500/admin.html` for the admin page. Opening the files directly doesn't work, because the API only accepts pages from ports 3000 and 5500.

## Limits

- The groups are random. The app shuffles everyone who wants the same room size, cuts the list into groups and scores them afterwards. It does not search for the best match.
- The admin page ignores gender and AC when it makes groups. In my test run, 21 of 31 groups mixed men and women.
- The scores contain random changes, so the same group gets a different score each time.
- There is no login. Anyone who can open the admin page can read and delete applications.
- There are no real rooms in it: no room numbers, no manual assignment and no status for the student.
- It is not an official SRM app.
