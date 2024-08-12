# Getting Started with Husky Routing
Welcome to the Husky Routing wiki! This guide will help you get started with using Husky Routing in your project.

## Prerequisites

 Ensure you have [Bun](https://bun.sh) installed on your machine. You can install Bun by running:

**Linux & MacOS**
```bash
curl -fsSL https://bun.sh/install | bash
```
**Windows**
```bash
powershell -c "irm bun.sh/install.ps1 | iex"
```

## Installation
To install Husky Routing, you can use the following command:
```bash
bun add husky-routing
```

An offical template for Husky Routing is coming soon

## Guides 
**Example - Create a basic server**
```js
import { Output, Husky, Router } from "husky-routing";

const server = new Husky({
    port: 8080
})

server.use(new Router("")
    .get("/", (req) => {
        return new Response("Hello World");
    })
);

server.start({callback: (port) => {
    Output.info(`Server started on port ${port}`);
}});
```

**Example - Use params**
```js
import { Output, Husky, Router } from "husky-routing";

const server = new Husky({
    port: 8080
})

server.use(new Router("")
    .get("/", (req) => {
        return new Response("Hello World");
    })
    .get("/:name", (req, params) => {
        const { name } = params;
        return new Response("Hello World , "+name);
    }
);

server.start({callback: (port) => {
    Output.info(`Server started on port ${port}`);
}});
```



_**Please note that the documentation is still under development**_