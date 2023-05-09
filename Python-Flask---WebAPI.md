# Flask
## Start flask application
``` python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```  
Execute the flask python file:  
`flask --app [python filename] run`


# Host Flask on IIS
## Windows Feature
- Open "Turn Windows Feature on or off" and enable "CGI' under "IIS/WWW Services/Application Development Features"

## Install & enable wfastcgi
- Execute `pip install wfastcgi` to install wfastcgi
- Go to your Python\Scripts folder  
You may find the Python folder location by `where python`  
Then execute the wfastcgi-enable.exe  
Or you may execute `wfastcgi wfastcgi-enable` to enable wfastcgi


# References
[如何將 Django 架設在 IIS 上](https://ithelp.ithome.com.tw/articles/10210064)  
[Deploy a Python Flask Application in IIS Server and run on machine IP address](https://medium.com/@dpralay07/deploy-a-python-flask-application-in-iis-server-and-run-on-machine-ip-address-ddb81df8edf3)  
