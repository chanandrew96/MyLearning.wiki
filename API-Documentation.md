| Type | Documentation | Reference |
| --- | --- | --- |
| Specification with Tool | [Swagger](https://swagger.io/docs/specification/adding-examples/) | [Flask-RESTX][Flask-RESTX-Swagger] |
| | | [Swagger Client](https://editor.leonh.space/2022/openapi/#swagger-client-yong-fa) |
| Tool | [Redoc](https://github.com/Redocly/redoc) | Using OpenAPI Standard (fka Swagger) |
| Specification | [OpenAPI](https://www.openapis.org/) | [Work with WebSphere Application Server Liberty (Java)](https://www.ibm.com/docs/zh-tw/was-liberty/base?topic=liberty-generating-rest-api-documentation-openapi) |
| | | [FaskAPI + OpenAPI](https://editor.leonh.space/2022/openapi/#openapi-yu-fastapi) |

# Swagger
## Work with Flask
| Library | Description | 
| --- | --- |
| Flask-RESTful | Create RESTful API |
| [Flask-RESTPlus][Flask-RESTPlus-Swagger] | Added Swagger into Flask-RESTful to generate API Documentation |
| [Flask-RESTX][Flask-RESTX-Swagger] | New version based / forked from Flask-RESTPlus due to lack of maintenance of Flask-RESTPlus |

## Use Swagger (Flask-RESTX) with API Core
doc - Swagger route root  
``` Python 
# Browse to http://127.0.0.1:[HOST PORT]/api/doc for Swagger doc
api = Api(app, version='0.0.1', title='Flask-RESTX and Swagger test', doc='/api/doc')
# Disable Swagger in Flask-RESTX
api = Api(app, version='0.0.1', title='Flask-RESTX and Swagger test', doc=false)
```

### Documenting with the `@api.doc()` decorator
[Flask-RESTX Documentation Reference](https://flask-restx.readthedocs.io/en/latest/swagger.html#documenting-with-the-api-doc-decorator)
``` Python
@api.route('/my-resource/<id>', endpoint='my-resource')
@api.doc(params={'id': 'An ID'})
class MyResource(Resource):
    def get(self, id):
        return {}

    @api.doc(responses={403: 'Not Authorized'})
    def post(self, id):
        api.abort(403)
```

# OpenAPI
## Generate TypeScript using OpenAPI Documentation
[真・用 OpenAPI 打通前後端任督二脈](https://editor.leonh.space/2022/openapi-ts-codegen/)  


# [42crunch](https://42crunch.com/)


# References
[difference between Flask-RESTful and Flask-RESTx](https://stackoverflow.com/questions/71061348/difference-between-flask-restful-and-flask-restx)  
[Flask RestPlus VS flask-restx](https://www.libhunt.com/compare-flask-restplus-vs-flask-restx)  
[月光下的Flask之旅系列 第 28 篇 - Day 28 Flask-RESTX](https://ithelp.ithome.com.tw/articles/10273719)  
[Flask 学习-46.Flask-RESTX 生成 Swagger 文档入门教程](https://www.cnblogs.com/yoyoketang/p/16656220.html)  
[Documenting with the decorator](https://flask-restx.readthedocs.io/en/latest/swagger.html#documenting-with-the-api-doc-decorator)




[Flask-RESTX-Swagger]: https://flask-restx.readthedocs.io/en/latest/swagger.html
[Flask-RESTPlus-Swagger]: https://flask-restplus.readthedocs.io/en/stable/swagger.html