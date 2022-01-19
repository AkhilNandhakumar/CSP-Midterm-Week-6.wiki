# MVC

***

## Model [(reviews database model code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/crud/model.py)
* Model is the creation of a class which builds the structure of the database (table with columns and rows)
* Includes the database and model.py file (in my website)

## View [(frontend html code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/crud/templates/crud/crud.html) [(search frontend code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/crud/templates/crud/search.html)
* The View is the frontend on a website/program where data from the database is searched/displayed
* Includes HTML and Javascript (reviews.html and search.html)
* The search.html page builds html based on the data being searched for using Javascript

## Control [(reviews database control code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/crud/app_crud.py#L79)
* The Control is where routes are created to send information between the Model and the View
* CRUD features and routes are set up as python functions in app_crud.py (control file)

### COMPLETE