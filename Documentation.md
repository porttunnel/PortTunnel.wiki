# Documentation

## Web UI
- Visit `http://localhost:8000`
- Enter VPS connection details
- Manage tunnels (Add / Delete / Toggle Active)

## CLI Usage
```bash
# List tunnels
porttunnel list

# Add tunnel
porttunnel add myapp 8080 80

# Delete tunnel
porttunnel delete myapp

# Show server info
porttunnel server
