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
[Deploy a Python Flask Application in IIS Server and run on machine IP address](https://medium.com/@dpralay07/deploy-a-python-flask-application-in-iis-server-and-run-on-machine-ip-address-ddb81df8edf3)  
[IIS部署python Web 使用Flask](https://medium.com/ai%E5%8F%8D%E6%96%97%E5%9F%8E/iis%E9%83%A8%E7%BD%B2python-web-%E4%BD%BF%E7%94%A8flask-89263dd8f945)  
[如何將 Django 架設在 IIS 上](https://ithelp.ithome.com.tw/articles/10210064)  

