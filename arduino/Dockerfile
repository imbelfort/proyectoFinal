# Use official lightweight Python image
FROM python:3.10-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Set work directory
WORKDIR /app

# Install system dependencies if any are needed (minimal)
# Note: we use opencv-python-headless to avoid installing heavyweight GUI packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install specific Python dependencies directly to keep the image lightweight
RUN pip install --no-cache-dir \
    Flask==2.2.3 \
    requests==2.32.3 \
    pyserial==3.5 \
    python-dotenv==1.0.1 \
    opencv-python-headless==4.10.0.84 \
    pyOpenSSL==24.0.0 \
    cryptography==42.0.5

# Copy the application code
COPY . /app/

# Expose port
EXPOSE 3000

# Run the Flask app
CMD ["python", "app.py"]
