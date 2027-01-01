# Red Hat Hardened Images (ADR 0002: hi/* first). Pinned tag@digest; bump both together.
FROM registry.access.redhat.com/hi/python:3.12-builder@sha256:8edc3782378ab532387d03d26aba80420db1b43710d315b361b248703748e08d AS builder

USER 0
WORKDIR /build

# Copy requirements first for better caching
COPY requirements.txt .
RUN python3.12 -m venv /opt/venv && \
    /opt/venv/bin/pip install --no-cache-dir -r requirements.txt && \
    chgrp -R 0 /opt/venv && chmod -R g=u /opt/venv

FROM registry.access.redhat.com/hi/python:3.12@sha256:186f4e8dd96886e498ddcbb8ef06a8f5910fe0a834622d6f1ddc78a1075e9e5a

WORKDIR /app
ENV PATH=/opt/venv/bin:$PATH \
    PYTHONUNBUFFERED=1

COPY --from=builder /opt/venv /opt/venv
COPY *.py ./

# Runs under OpenShift's arbitrary UID (group 0); the image default is non-root 65532.
USER 65532

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD ["python3", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=5)"]

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
