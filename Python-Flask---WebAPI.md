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

## IIS Permission Setting
Add Permission for IUSR in order for IIS to access your application folder  
```console
icacls . /grant "NT AUTHORITY\IUSR:(OI)(CI)(RX)"
icacls . /grant "Builtin\IIS_IUSRS:(OI)(CI)(RX)"
```
Or you can add permission using the GUI  
Search user "IUSR" and "IIS_IUSRS" and grant the permission  

## IIS Setting
When wfastcgi enabled, you should able to find the "FastCGI Settings" in your IIS root  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/3eac98c2-e103-42c6-b495-2acac165cfaa)  
In your Site Application, open "Handler Mappings" page and select "Add Module Mapping..." on Actions  
<pre>
<b>Request path:</b>
*
<b>Module:</b>
FastCgiModule
<b>Executable (optional):</b>
[YOUR_PYTHON_EXE_PATH]|[YOUR_WFASTCGI_EXE_PATH]
<b>Name:</b>
FlaskHandler
</pre>
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/bfc81635-1a40-4323-bc33-33dffe8af350)  
<pre>
Click the <b>"Request Restrictions..."</b> button
Uncheck the <b>"Invoke handler only if request is mapped to:"</b> checkbox
</pre>
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/6f0a40ee-92da-4858-9775-051f20644f47)  
Back to the IIS root FastCGI Settings, and you should able to see record which "Full Path" and "Arguments" defined with your Python and wfastcgi path  
Double click to Edit the record  
Edit the Environment Variables under FastCGI Properties  
<pre>
<b>Create 2 new members</b>
<b>Name:</b> PYTHONPATH
<b>Value:</b> [YOUR_APPLICATION_ROOT_FOLDER]

<b>Name:</b> WSGI_HANDLER
<b>Value:</b> [YOUR_ENTRY_PY_FILE_NAME].app
</pre>
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/67873c9a-b1ff-4480-bb44-f463fd0e2e34)  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/6e3fe806-dfe3-4bf8-9e5f-246b71dda7f5)  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/aa430181-d8bd-4e1a-848e-c9ecba62c0b0)  

# References
[Deploy a Python Flask Application in IIS Server and run on machine IP address](https://medium.com/@dpralay07/deploy-a-python-flask-application-in-iis-server-and-run-on-machine-ip-address-ddb81df8edf3)  
[IIS部署python Web 使用Flask](https://medium.com/ai%E5%8F%8D%E6%96%97%E5%9F%8E/iis%E9%83%A8%E7%BD%B2python-web-%E4%BD%BF%E7%94%A8flask-89263dd8f945)  
[如何將 Django 架設在 IIS 上](https://ithelp.ithome.com.tw/articles/10210064)  

