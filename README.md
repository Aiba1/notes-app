Notes App

A web app for organizing study notes, built with Python and Flask. Students register, keep notes in folders, search them, and can ask Google Gemini to rewrite a note into clearer text.

Why

Students keep notes in many different places: chats, phone notes, paper, documents. Notes get lost and are hard to find before an exam. This app is a first step toward one simple place for study notes. It is also a prototype for a planned mobile version.

Features
Accounts: register, log in, log out (Flask-Login sessions).
Notes: create, edit and list your own notes.
Folders: group notes into folders, with a note count per folder.
Search: find notes by text inside the current folder.
AI improve: on request, a note is sent to the Gemini API and saved as a clearer, polished version. If the API is unavailable, the note is still saved.
Profile: username, description and avatar.
Every query is scoped to the logged-in user, so users see only their own notes.
Tech stack
Area	Technology
Backend	Python 3.12, Flask, Flask-Login
Database	SQLite
AI	Google Gemini API (gemini-2.0-flash)
Frontend	Jinja2 HTML templates
Routes
Method	Path	What it does
GET, POST	/register	create an account
GET, POST	/login	log in
GET, POST	/notes	list notes and folders, add a note or folder, search (?q=), open a folder (?folder=)
POST	/notes/<id>/edit	edit a note
GET, POST	/profile	view and edit the profile
GET	/logout	log out
How to run
Clone the repository:
git clone https://github.com/Aiba1/notes-app.git
cd notes-app
Install the dependencies:
pip install flask flask-login requests
Set your Gemini API key (get one at Google AI Studio):
export GEMINI_API_KEY=your_key        # Windows: set GEMINI_API_KEY=your_key
Start the app:
python app.py
Open http://127.0.0.1:5000/register.

The SQLite database database.db is created on the first start.

Project structure
app.py          Flask app: routes, database setup, Gemini call
templates/      login, register, notes, profile pages
Next steps
Hash passwords (e.g. werkzeug.security)
Delete notes and folders
Markdown support in notes
Mobile version
