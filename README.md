# KnowTree – Tree-Based Request Navigator

## Group Members

• Raymart D. Aparre

• Krismarth Biron

• Shan Ashley C. Carillo

• Andre Pete E. Ebetuer

• Aljon C. Elis

• Krysha Loraine F. Fajura

• Samantha Shan A. Laguine

• Paul Ace O. Macalde

• Marian Andrea L. Murillo

• Marcus Alexander S. Rosales



Video presentation: [Watch on Google Drive](https://drive.google.com/drive/folders/1dxZvjhjCp1pM_02-Toa98498kg6tr6Cs?usp=sharing)



## Project Description

KnowTree is a guide that helps patients and guardians of a public hospital find the requirements, steps and fees for common requests, without having to ask around or line up just to find out what to bring.

The guide is organized as a tree data structure. Each section is a node that branches into more specific sections, and each request (a leaf) holds its requirements, steps and fees. Users start at the root and move down the tree until they reach the request they need. Hospital staff can log in to update the guide, and every change is recorded in an audit log.

KnowTree has two front ends that share the same data:

• a website (HTML, CSS and JavaScript) served by a small Python server, with text available in English and Filipino

• the original terminal program (python main.py)


## Features

• Step-by-step navigation through the tree to a request's requirements, steps and fees

• English and Filipino website text

• Staff login for updating the guide

• Automatic backup (data.json.bak) before every save

• Audit log of who changed what, and when

• Staff passwords stored as salted hashes

• Unit tests for the tree logic


## Requirements

• Python 3.9 or newer

• A web browser (for the website)

• No other packages or libraries to install



## Installation

Download or clone the project and extract it if it is a .zip file (for example, KnowTree.zip).
Open the KnowTree folder in VS Code (or any editor or terminal).
Check that Python is installed:


   
   python --version
   

## Running the Software

### Option A: Website

Open a terminal in the KnowTree folder (in VS Code: Terminal › New Terminal).
Run:


   
   cd backend
   python server.py
   

The browser opens at **http://localhost:8000**. If it doesn't, open that address yourself.
Stop the server with Ctrl+C.


On Windows you can also double-click run_website.bat.

**Note:** Opening `web/index.html` directly (double-click or VS Code Live Server) shows the design but cannot load the guide, because the data comes from `server.py`.


### Option B: Terminal Program

cd backend
python main.py

### Running the Tests

cd backend
python -m unittest -v test_tree

## Staff Login

To update the guide, log in on the website with:

• Username: admin

• Password: dsafinalproject


## Where Data Is Saved

All data files are in the backend folder and are shared by the website and the terminal program.

| File | What it holds |
|---|---|
| data.json | the guide (a .bak backup is made before every save) |
| users.json | staff accounts (passwords are stored as salted hashes) |
| audit_log.jsonl | change history: who did what, and when |

## Customizing the Website

• Colors and fonts: the :root block at the top of web/css/style.css.

• Website text (English and Filipino): web/js/strings.js.

• Screens: the view... functions in web/js/app.js (viewLanding, viewRole, viewRoot, viewSection, viewLeaf, and so on).

• Team profiles and contact details: the teamProfiles list in web/js/app.js.

• Team photos: place image files in web/images/, then set the matching profile's photo value to a path relative to web/index.html, for example:

  
  photo: "images/Raymart.jpg"
  

  Keep the filename and extension exactly as they appear in the folder (for example, images/Marcus.png). The photo is shown inside a circular crop. If a profile has no photo value, the built-in SVG placeholder is displayed instead.
