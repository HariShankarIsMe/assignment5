FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

# Copy code into the current working directory
COPY . .

CMD ["python", "app.py"]
