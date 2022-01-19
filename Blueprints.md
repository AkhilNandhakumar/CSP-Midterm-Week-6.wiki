# Blueprints
* Blueprint is a way to create a structure/organization of data in your python files
* It allows you to create flask routes in files other than main.py, and specifies the url and directory paths for the files and routes.
* The blueprint structure is created in the other python files and then is registered in main.py
***

### Creating Blueprint structure: [(Code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/4be012c9ac07697ce77e3cec1f870b1f22db21ce/crud/app_crud.py#L8-L14)

![](https://github.com/AkhilNandhakumar/CSP-Midterm-Week-6/blob/main/static/Screen%20Shot%202022-01-19%20at%2011.00.38%20AM.png?raw=true)

### Registering Blueprint in main.py: [(code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/4be012c9ac07697ce77e3cec1f870b1f22db21ce/main.py#L6-L7)

![](https://github.com/AkhilNandhakumar/CSP-Midterm-Week-6/blob/main/static/Screen%20Shot%202022-01-19%20at%2011.01.49%20AM.png?raw=true)

### Able to create routes in other files other than main (app_crud.route in app_crud.py file): [(code)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/4be012c9ac07697ce77e3cec1f870b1f22db21ce/crud/app_crud.py#L79-L130)

![](https://github.com/AkhilNandhakumar/CSP-Midterm-Week-6/blob/main/static/Screen%20Shot%202022-01-19%20at%2011.02.07%20AM.png?raw=true)

### COMPLETE