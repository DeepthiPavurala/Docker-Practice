FROM python:3.9-slim

# Set the working directory in the Image
WORKDIR /app

# Copy the current directory contents at /app
COPY . /app

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

#Run the application
CMD [ "python", "app.py" ]
