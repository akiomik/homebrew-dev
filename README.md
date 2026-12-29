# homebrew-dev

Personal Homebrew tap for development tools and libraries.

## Usage

```bash
# Add tap
brew tap akiomik/dev

# Install packages
brew install libuws
```

## Available Packages

### libuws

High-performance WebSocket and HTTP library for C++. Provides uWebSockets as a dynamic library with optional SSL support.

🔗 [GitHub repository](https://github.com/uNetworking/uWebSockets)

**Build options:**
```bash
# Install with SSL support (default)
brew install libuws

# Install without SSL support
HOMEBREW_LIBUWS_WITHOUT_OPENSSL=1 brew install libuws
```

**Usage:**
```cpp
#include <uWebSockets/App.h>

// HTTP server
auto app = uWS::App().listen(3000, [](auto *token) {
    if (token) {
        std::cout << "Listening on port 3000" << std::endl;
    }
}).run();

// HTTPS server (when built with SSL support)
auto ssl_app = uWS::SSLApp({
    .key_file_name = "key.pem",
    .cert_file_name = "cert.pem"
}).listen(3001, [](auto *token) {
    // ...
}).run();
```

## License

This repository is licensed under the [Apache License 2.0](LICENSE).

Individual packages have their own licenses. See each Formula file for package-specific license information.