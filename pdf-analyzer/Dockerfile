# Base image
FROM python:3.10-slim

# Set working directory
WORKDIR /app/backend

# Prevent Python from writing .pyc files
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV DEBIAN_FRONTEND=noninteractive

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential poppler-utils libgl1 \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# ✅ Install gunicorn
RUN pip install --no-cache-dir gunicorn

# Copy all project files
COPY . .

# Expose port 8000
EXPOSE 8000

# ✅ Start server using Gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
