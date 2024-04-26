## Contents
1. [Getting Code](#getting-code)
1. [Running Locally](#running-locally)

## Getting Code 
To start, we can first clone the repository by running:
```
git clone https://github.com/cse110-sp24-group23/warmup-exercise-team-1.git
```
Sentiment Rating Widget does not have any outside dependencies, so this will be able to run as-is.
## Running Locally

To make sure that the code is running correctly, we can take advantage of a simple python http server.

In our cloned directory, we can run 

Python 3.x:
```
python -m http.server $PORT_NUMBER
```
Python 2.x:
```
python -m SimpleHTTPServer $PORT_NUMBER
```
wherein any open port number can be specified.

Both of which will give us a simple http server which we can access on any browser by going to `localhost:$PORT_NUMBER`, where we can now access the widget.