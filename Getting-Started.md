### Getting Started

Welcome to Sprint, a fresh and efficient Go framework for building web applications. Let's dive into how you can create and run your first application with Sprint.

#### Step 1: Installation

1. **Install Go**: Make sure Go is installed on your system. You can download it from [Go's official site](https://golang.org/dl/).

2. **Install Sprint**: You can install the Sprint framework by running the following command. This will install the `v0.0.1` version of Sprint along with its server package.

   ```bash
   go get github.com/zlorgoncho1/sprint@v0.0.1
   go get github.com/zlorgoncho1/sprint/server
   ```

#### Step 2: Creating Your First Sprint Application

Create a simple "Hello" module in Sprint that dynamically greets users based on a URL parameter.

```go
package main

import (
	"github.com/zlorgoncho1/sprint/core"
	"github.com/zlorgoncho1/sprint/server"
)

func hello(request core.Request) core.Response {
	name := request.Params["name"]
	return core.Response{Content: "<h1>Bonjour " + name + "</h1>", ContentType: core.HTML}
}

func HelloController() *core.Controller {
	var HelloController = &core.Controller{Name: "HelloController", Path: "hello"}
	HelloController.AddRoute(core.GET, ":name", hello)
	return HelloController
}

func HelloModule() *core.Module {
	return &core.Module{
		Name: "HelloModule",
		Controllers: []*core.Controller{
			HelloController(),
		},
	}
}

func main() {
	server := &server.Server{Host: "localhost", Port: "8000"}
	server.Start(HelloModule())
}
```

#### Step 3: Run Your Application
Execute your application using:

```bash
go run main.go
```

#### Step 4: Accessing the Application
Open your browser and go to `http://localhost:8000/hello/YourName` (substitute `YourName` with any name). You'll be greeted with the message, "Bonjour YourName".

#### What's Next?
Now that you've got a taste of Sprint, feel free to expand your application or start a new project. Sprint is continuously evolving, and we encourage contributions, whether in the form of feature development, bug fixes, or documentation improvements.

Enjoy building with Sprint and explore the power of Go in web development!