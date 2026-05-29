# TinyHTTP

A small, fast, and portable HTTP/1.1 server written in C for embedded and desktop systems.

TinyHTTP is designed to provide a lightweight HTTP server with predictable memory usage, zero-copy request parsing, and minimal dependencies. The core is platform-independent and can be integrated with operating systems such as Zephyr RTOS, Linux, or custom environments.

## Features

- Portable C implementation
- HTTP/1.1 support
- Zero-copy request parsing
- Static route tables
- No dynamic memory allocation required
- Small memory footprint
- POSIX and Zephyr backends
- Easy integration into existing projects
- MIT licensed

## Design Goals

- Small code size
- Fast request processing
- Predictable resource usage
- Embedded-friendly APIs
- Platform-independent core
- Easy testing on desktop systems

## Non-Goals

TinyHTTP intentionally does not aim to become a web framework.

The following features are currently out of scope:

- HTTP/2
- HTTP/3
- WebSockets
- Dynamic route registration
- Template engines
- ORM/database integrations
- Large dependency chains

## Architecture

```text
+-----------------------+
| Application Handlers  |
+-----------------------+
           |
+-----------------------+
| Router                |
+-----------------------+
           |
+-----------------------+
| HTTP Core             |
|  - Parser             |
|  - Request Model      |
|  - Response Builder   |
+-----------------------+
           |
+-----------------------+
| Platform Backend      |
|  - POSIX              |
|  - Zephyr             |
|  - Custom             |
+-----------------------+
           |
+-----------------------+
| Socket Layer          |
+-----------------------+
```

## Example

```c
static int hello_handler(
    const thttp_request_t *req,
    thttp_response_t *res,
    void *ctx)
{
    return thttp_text(res, 200, "Hello, World!");
}

static const thttp_route_t routes[] = {
    THTTP_GET("/", hello_handler),
};

int main(void)
{
    thttp_server_t server;

    thttp_init(&server, &(thttp_config_t){
        .port = 8080,
        .routes = routes,
        .route_count = ARRAY_SIZE(routes),
    });

    thttp_run(&server);

    return 0;
}
```

## Zero-Copy Parsing

TinyHTTP avoids unnecessary memory allocations and string copies.

Incoming requests are parsed directly from the receive buffer. Request fields reference spans within the original buffer:

```c
typedef struct {
    uint16_t off;
    uint16_t len;
} thttp_span_t;
```

This approach reduces memory consumption and improves performance on constrained devices.

## Supported Platforms

### Linux

- POSIX sockets
- GCC
- Clang

### Zephyr RTOS

- Native networking stack
- `zsock_*` API
- West module integration

### Custom Platforms

The HTTP core is independent of any operating system.

A custom backend can be implemented through a small transport interface.

## Building

### Linux

```bash
cmake -B build
cmake --build build
```

### Zephyr

```bash
west build -b native_sim samples/hello_world
```

## Roadmap

### Version 0.1

- [ ] HTTP request parser
- [ ] HTTP response builder
- [ ] Static routing
- [ ] POSIX backend

### Version 0.2

- [ ] Zephyr backend
- [ ] Query string parsing
- [ ] Header lookup helpers

### Version 0.3

- [ ] Path parameters
- [ ] Middleware support
- [ ] Keep-alive connections

### Version 1.0

- [ ] Stable public API
- [ ] Documentation
- [ ] Unit tests
- [ ] Benchmarks

## Why Another HTTP Server?

Many embedded HTTP servers are tightly coupled to a specific RTOS, networking stack, or SDK.

TinyHTTP aims to provide:

- a reusable HTTP core,
- a portable architecture,
- predictable memory usage,
- and a developer-friendly API.

Write once, run on Linux, Zephyr, or your own platform.

## License

MIT License
