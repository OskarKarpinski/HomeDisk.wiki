# Configure server

## 🔒 Generate development TLS certificate

```bash
# Generate private key
openssl genrsa -out cert.key 204
# Generate certificate
openssl req -new -x509 -key cert.key -out cert.pem -days 365
```

## 🔧 Configuration file

The configuration file must be in the working directory and must be named `config.toml`.

```toml
[http]
host = "0.0.0.0"            # HTTP(S) server address
httpPort = 80               # HTTP server port (this is redirect to https port)
httpsPort = 443             # HTTPS server port
cors = ["localhost:8080"]   # CORS domains
tlsCert = "./cert.pem"      # Path to the TLS certificate file
tlsKey = "./cert.key"       # Path to the TLS key file
```
