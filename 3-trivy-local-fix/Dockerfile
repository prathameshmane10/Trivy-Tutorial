FROM python:3.12-slim

# Upgrade Python packaging tools
RUN python -m pip install --no-cache-dir --upgrade \
    "pip>=26.2.0" \
    "setuptools>=84.1.0" \
    "wheel>=0.46.2" \
    "jaraco.context>=6.1.0"

# Install application dependencies
RUN python -m pip install --no-cache-dir flask

WORKDIR /app

COPY app.py .

# Run application as a non-root user
RUN useradd --create-home appuser
USER appuser

CMD ["python", "-u", "app.py"]