# Worker Service

Python Celery worker with intentionally vulnerable dependencies for Harness CI security scanning demo.

## Vulnerable Dependencies
- `Pillow@8.3.1` - Heap buffer overflow
- `PyYAML@5.4` - Arbitrary code execution
- `cryptography@3.4.7` - OpenSSL CVEs
- `requests@2.25.1` + `urllib3@1.26.5` - CRLF injection
- `paramiko@2.7.2` - Authentication bypass
- `Jinja2@3.0.1` - Sandbox escape

## Docker
```bash
docker build -t worker-service .
docker run worker-service
```

## Tasks
- `process_image` - Download and resize images
- `send_notification` - Send webhook notifications
- `generate_report` - Generate reports from YAML configs
