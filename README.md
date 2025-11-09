# Flask Cafe Wifi Directory

![Cafe Page](demo2.png)
![Add Page](demo1.png)

A Flask web app that lets users submit and view a list of cafes along with ratings for coffee, wifi,
and power socket availability. Data is stored in a CSV file and displayed in a Bootstrap-styled table.

## Features

- Add a new cafe with:  
  - name  
  - Google Maps location URL  
  - opening & closing time  
  - coffee rating  
  - wifi rating  
  - power socket availability  
- View all cafes submitted in a table format
- Uses Flask-WTF for form validation
- Bootstrap styling + custom CSS

## Routes

- `/`  
  Home page with description and a button to view cafes.

- `/add`  
  Shows a form to submit a new cafe.  
  You must POST a valid cafe name, location URL, time range, and ratings.  
  **This route also handles form submission and CSV appending.**

- `/cafes`  
  Displays all submitted cafes in a Bootstrap table format.  
  Data is pulled from `cafe-data.csv`.

## Project Structure

.
├── static/  
│   └── css/  
│       └── styles.css  
├── templates/  
│   ├── base.html  
│   ├── index.html  
│   ├── add.html  
│   └── cafes.html  
├── cafe-data.csv  
├── main.py  
├── requirements.txt  
└── README.md

## How to Run

1. Clone the repository:

   git clone https://github.com/TabasomJebreili/flask-cafe-wifi-directory.git  
   cd flask-cafe-wifi-directory

2. Create virtual environment (optional):

   python -m venv venv  
   source venv/bin/activate  (or venv\Scripts\activate on Windows)

3. Install dependencies:

   pip install -r requirements.txt

4. Run the app:

   python main.py

5. Open your browser and go to:

   http://127.0.0.1:5000

## Notes

- Data is stored in `cafe-data.csv`. Each new row is appended on form submission.
- App uses Flask-WTF and a SECRET_KEY for CSRF protection.
- This is for development
