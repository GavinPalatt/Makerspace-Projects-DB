# Makerspace-Projects-DB
import sqlite3, json
from http.server import SimpleHTTPRequestHandler, HTTPServer

class Server(SimpleHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/projects":
            db = sqlite3.connect("projects.db")
            rows = db.execute("SELECT * FROM projects").fetchall()
            db.close()
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            self.wfile.write(json.dumps(rows).encode())
        else:
            super().do_GET()

    def do_POST(self):
        rows = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        db = sqlite3.connect("projects.db")
        db.execute("DELETE FROM projects")
        db.executemany("INSERT INTO projects VALUES (NULL,?,?,?,?,?,?,?,?,?)", rows)
        db.commit()
        db.close()
        self.send_response(200)
        self.end_headers()

db = sqlite3.connect("projects.db")
db.execute("CREATE TABLE IF NOT EXISTS projects (id INTEGER PRIMARY KEY, name TEXT, materials TEXT, equipment TEXT, time TEXT, supplies TEXT, link TEXT, person TEXT, contribution TEXT, cost TEXT)")
db.close()

HTTPServer(("", 8080), Server).serve_forever()
