# Getting Started with RESTful APIs Using Go (Golang)

## 1. Title & Objective

**Title:**  
Getting Started with RESTful APIs Using Go

**Objective:**  
The goal of this project is to learn and teach how to build a simple RESTful API using **Go (Golang)** which is a fast, modern programming language used for backend systems and cloud services.  
You’ll learn how to:
- Create a basic API endpoint using Go.
- Return structured JSON data via HTTP.
- Test your API using curl or Postman.

**Why I chose this technology:**  
I wanted to explore Go because it’s known for speed, simplicity, and efficient backend development. REST APIs are fundamental to modern web applications, and Go’s `net/http` package makes it easy to build one from scratch.

**End Goal:**  
A working RESTful API with a `/hello` endpoint that returns a JSON message, and a `/users` endpoint for listing and adding users.

## 2. Quick Summary of the Technology

**What is a RESTful API?**  
A RESTful API (Representational State Transfer) is a design style for building web services.  
It uses standard HTTP methods:
- **GET** – Retrieve data  
- **POST** – Create new data  
- **PUT** – Update existing data  
- **DELETE** – Remove data  

**Where it’s used:**  
Everywhere — from mobile apps and web apps to IoT devices.  
APIs connect frontend and backend systems.

**Real-world example:**  
The GitHub REST API allows developers to access repos, commits, and user data programmatically

## 3. System Requirements

**Operating System** - Windows / macOS / Linux 
**Code Editor** - VS Code, Sublime Text, or any IDE supporting Go 
**Language** - Go (Golang) 
**Dependencies** - Standard Go libraries (`net/http`, `encoding/json`) 
**Testing Tools** - Terminal, cURL, or Postman 

## 4. Installation & Setup Instructions

### Step 1: Install Go

#### macOS (Homebrew)
```bash
brew install go
go version
```

#### Linux (Debian/Ubuntu)
```bash
sudo apt update
sudo apt install -y golang-go
go version
```

#### Windows (Chocolatey)
```bash
choco install golang
go version
```

### Step 2: Setup Project Folder
```bash
mkdir restfulapi-demo
cd restfulapi-demo
go mod init restfulapi-demo
```

### Step 3: Create `main.go`
```go
package main

import (
    "encoding/json"
    "net/http"
)

type Message struct {
    Message string `json:"message"`
}

func helloHandler(w http.ResponseWriter, r *http.Request) {
    response := Message{Message: "Hello, RESTful API!"}
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

func main() {
    http.HandleFunc("/hello", helloHandler)
    http.ListenAndServe(":8080", nil)
}
```

---

### Step 4: Run Your API
```bash
go run main.go
```

Then open your browser or use curl:
```bash
curl http://localhost:8080/hello
```

**Expected Output:**
```json
{
  "message": "Hello, RESTful API!"
}
```

## 5. Minimal Working Example Explained

The code:
- Imports Go’s built-in `net/http` and `encoding/json` packages.
- Defines a handler (`helloHandler`) that sends JSON as a response.
- Sets up a local server on port `8080`.

This minimal example is your “Hello World” for RESTful APIs.

## 6. AI Prompt Journal
 “Explain RESTful APIs like I’m a beginner.
[The AI explained HTTP methods, endpoints, and JSON formatting clearly.
Helped me understand REST architecture basics. ]

“Show me how to build a REST API in Go
 [Provided Go boilerplate for server setup and JSON responses.
 Guided me in creating the initial code structure.]

 “How do I test an API using curl?
  [Listed sample commands for GET and POST requests.
   Useful for debugging and validating my endpoints.]
   
“How do I fix Go port binding errors?
[Explained how to check running processes and free ports.
 Solved my “port already in use” error quickly.]



## 7. Common Issues & Fixes
 Port already in use-`listen tcp :8080: bind: address already in use`
 Stop the running process or change port to `8081`.
 JSON not showing-Blank page in browser-Add `Content-Type: application/json` header.
`go: command not found`
Go command fails -Ensure Go is installed and PATH variable is set.
 Invalid JSON from Postman | Error 400 | Verify you’re sending valid JSON and correct headers.


## 8. References

- [Go Official Documentation](https://go.dev/doc/)
- [Go net/http Package Docs](https://pkg.go.dev/net/http)
- [RESTful API Design Tutorial](https://restfulapi.net/)
- [Postman for API Testing](https://www.postman.com/)
- [GitHub REST API Docs](https://docs.github.com/en/rest)

## 9. Reflection

Working on this project taught me how REST APIs work behind the scenes.  
Using **AI assistance** helped me:
- Clarify Go syntax and setup faster.
- Understand HTTP request-response flow.
- Solve errors without relying solely on external tutorials.

This experience showed how AI can boost productivity and make learning new tech more efficient.


## 10. Author & Submission Info

**Author** [Lydia Wambui]
| **GitHub Repo Link** [https://github.com/WambuiMurugi/restifulapi-demo/blob/main/README.md]


