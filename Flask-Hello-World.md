# Flask Hello World

This is a simple Flask application that demonstrates the basic usage of Flask and routing. It provides two routes: a default route ("/") that returns a "Hello, World!" message, and a "/greet" route that expects a POST request with a "name" parameter in the form data.

```
from flask import Flask, request

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

@app.route('/greet', methods=['POST'])
def greet():
    name = request.form.get('name')
    if name:
        return f'Hello, {name}!'
    else:
        return 'Please provide a name.'

if __name__ == '__main__':
    app.run(debug=True)
```

# Running Flask Apps

1. Start the application by running the Python script:

```
$ python app.py
```

2. Open a web browser or use a tool like cURL or Postman to interact with the application.

* Access the default route:
  * URL: http://localhost:5000/
  * Method: GET
  * Response: "Hello, World!"

* Send a POST request to the "/greet" route with a name parameter:
  * URL: http://localhost:5000/greet
  * Method: POST
  * Form Data: name=John
  * Response: "Hello, John!"

* Send a POST request to the "/greet" route without a name parameter:
  * URL: http://localhost:5000/greet
  * Method: POST
  * Form Data: (no name parameter)
  * Response: "Please provide a name."

## Conclusion
This Flask Hello World application demonstrates the basic structure and functionality of a Flask application. It provides a foundation for building more complex web applications using Flask's routing and request handling capabilities. Feel free to modify and expand upon this code to suit your specific application requirements.



