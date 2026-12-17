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

<html>
<body>

<h1>Students Projects Database</h1>
<button onclick="addRow()">Add Project</button>
<input id="search" placeholder="Search projects...">
<span id="status">Loading...</span>

<table border="1">
<tr>
<th>Name</th><th>Materials</th><th>Equipment</th><th>Time</th>
<th>Supplies</th><th>Link</th><th>Person</th>
<th>Contribution</th><th>Cost</th><th>Delete</th>
</tr>
<tbody id="body"></tbody>
</table>

<script>
let body = document.getElementById("body");
let status = document.getElementById("status");
let timer;

function addRow(values = []) {
    let row = body.insertRow();
    for (let i = 0; i < 9; i++) {
        let input = document.createElement("input");
        input.value = values[i] || "";
        row.insertCell().append(input);
    }

    let button = document.createElement("button");
    button.innerText = "X";
    button.onclick = () => {
        row.remove();
        save();
    };
    row.insertCell().append(button);
    save();
}

async function load() {
    let rows = await (await fetch("/projects")).json();
    body.innerHTML = "";
    rows.forEach(row => addRow(row.slice(1)));
    status.innerText = "Loaded";
}

async function save() {
    clearTimeout(timer);
    status.innerText = "Not saved";

    timer = setTimeout(async () => {
        status.innerText = "Saving...";
        let rows = [...body.rows].map(row =>
            [...row.querySelectorAll("input")].map(input => input.value)
        );

        try {
            let response = await fetch("/projects", {
                method: "POST",
                body: JSON.stringify(rows)
            });
            status.innerText = response.ok ? "Saved" : "Not saved";
        } catch {
            status.innerText = "Not saved";
        }
    }, 500);
}

document.getElementById("search").oninput = function() {
    let search = this.value.toLowerCase();

    [...body.rows].forEach(row => {
        row.style.display = [...row.querySelectorAll("input")]
            .some(input => input.value.toLowerCase().includes(search))
            ? "" : "none";
    });
};

body.oninput = save;

load();
</script>
</body>
</html>
