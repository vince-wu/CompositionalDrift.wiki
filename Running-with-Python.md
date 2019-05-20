### Running Locally with Python 

* Download and install Python 3.5+

* (Optional but recommend) Set up a python virtual environment using `virtualenv`

* Clone into your local repository:

`git clone https://github.com/vince-wu/CompositionalDrift.git`

* Navigate into the CompositionDrift directory and install all dependencies:

`pip install -r requirements.txt`

* Run the program:

`python polymerApp.py`

* To compile the python code into an executable, run:

`pyinstaller --onefile --windowed --icon=static/app.ico polymerApp.py`