FROM python:3.9-slim

# Set the working directory in the Image
WORKDIR /app

# Copy the current directory contents at /app
COPY requirements.txt .

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

#Run the application
CMD [ "python", "app.py" ]
