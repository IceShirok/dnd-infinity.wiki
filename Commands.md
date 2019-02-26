## Unit Tests
To run the project's unit tests, simply run:

```
python -m unittest discover
```

## Web Application
The web application currently serves as a testing ground to view the PC model in a web browser.

To run the web application, run the following commands:

```
# Windows Powershell
$env:FLASK_APP = "app"
$env:FLASK_DEBUG = "development"
flask run
```

## Character Sheet PDF Generator (WIP)
The character sheet PDF generator creates a PDF from the PC model in LaTeX.

While there is a working version of the generator, the LaTeX document format is still being worked on to make it more tabletop-friendly.