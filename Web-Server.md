## Start file HTTP server

Start a HTTP server that serves files in the local directory.

Listen on default port (8000):
```
python3 -m http.server
```

Or a custom port:
```
python3 -m http.server 9000
```

Or listen on all interfaces:
```
python -m http.server --bind 0.0.0.0
```
