FROM python:3.11-slim

WORKDIR /app

RUN apt-get update -y && apt-get install -y build-essential libpq-dev && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --upgrade pip setuptools wheel && \
    pip install "werkzeug==2.3.7" && \
    pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
