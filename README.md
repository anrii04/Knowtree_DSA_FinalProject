Knowtree-A-Tree-Based-Request-Navigator-for-Patients-and-Guardians-in-a-Philippine-Public-Hospital
KnowTree: a tree-based request navigator that guides patients and guardians in a Philippine public hospital from a general need to the exact requirements, steps, and fees for their situation. English/Filipino, staff editing tools, and a terminal version. Data Structures and Algorithms final project, PUP.

a website (HTML + CSS + JavaScript), run by a small Python server
the original terminal program (python main.py)


## Folder layout

KnowTree/
├── README.md
├── run_website.bat        double-click on Windows to start the website
├── backend/               Python
│   ├── server.py          runs the website and its API (standard library only)
│   ├── main.py            terminal program
│   ├── tree.py            the tree and its functions
│   ├── node.py            one box in the tree
│   ├── storage.py         saves/loads data.json and users.json (with backups)
│   ├── log.py             staff accounts and passwords
│   ├── audit.py           change history (audit_log.jsonl)
│   ├── language.py        English / Filipino text for the terminal program
│   ├── patient.py         patient mode (terminal)
│   ├── staff.py           staff mode (terminal)
│   ├── test_tree.py       automated tests
│   └── data.json          the guide (categories and procedures)
└── web/                   website
    ├── index.html         page skeleton
    ├── css/style.css      all styles (colors are at the top in :root)
    ├── images/            team profile photos (JPG, PNG and GIF)
    └── js/
        ├── strings.js     English / Filipino text for the website
        └── app.js         screens, search, staff tools, calls to server.py

## Run the website

You need Python 3.9 or newer. Nothing else to install.

Open the KnowTree folder in VS Code.
Open a terminal (Terminal › New Terminal) and run:


   
   cd backend
   python server.py
   

The browser opens at **http://localhost:8000**. Stop the server with Ctrl+C.


On Windows you can also double-click run_website.bat.

Opening web/index.html directly (double-click, or VS Code Live Server)
shows the design but can't load the guide, because the data comes from server.py.

## Run the terminal program

cd backend
python main.py

## Run the tests

cd backend
python -m unittest -v test_tree

## Staff log in

Log in with admin / dsafinalproject. 

## Where things are saved

All in the backend folder, shared by the website and the terminal program:

| File | What it holds |
|---|---|
| data.json | the guide (a .bak backup is made before every save) |
| users.json | staff accounts (passwords are stored as salted hashes) |
| audit_log.jsonl | change history: who did what, and when |

## Changing the look

Colors and fonts: the :root block at the top of web/css/style.css.
Website text in English and Filipino: web/js/strings.js.
Screens: the view... functions in web/js/app.js

  (viewLanding, viewRole, viewRoot, viewSection, viewLeaf, …).
Team profiles and their contact details: the teamProfiles list in

  web/js/app.js.
Team photos: place image files in web/images/, then set the matching

  profile's photo value to a path relative to web/index.html, for example:

  
  photo: "images/Raymart.jpg"
  

  Keep the filename and extension exactly as they appear in the folder
  (for example, images/Marcus.png). The profile photo is shown inside a
  circular crop. If a profile has no photo value, the built-in SVG placeholder
  is displayed instead.
