# Hello World

A minimal static page for a one-hour Singapore Alibaba Cloud spot ECS demo.

## Run locally

```bash
python3 -m http.server 8080
```

Open http://127.0.0.1:8080

## Production on ECS

The instance clones this repository and serves `index.html` on port 80.
