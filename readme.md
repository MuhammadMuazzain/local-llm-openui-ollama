Local LLM Deployment with Open WebUI and Ollama

This guide provides step-by-step instructions for running a local Large Language Model (LLM) using Docker with Ollama as the model runtime and Open WebUI as the user interface.

By following this guide, you will deploy a fully functional local AI assistant that runs entirely on your machine without relying on external APIs.

Architecture Overview

The deployment uses the following architecture:

Open WebUI (User Interface)
        ↓
Ollama API (LLM Runtime)
        ↓
Local LLM Model (e.g., Llama 3.1)

Components:

Component	Description
Docker	Container platform used to run services
Ollama	Runtime for running local language models
Open WebUI	Browser-based interface for interacting with models
LLM Model	Language model such as Llama 3.1
Prerequisites

Before starting, ensure that the following software is installed on your machine:

Docker

Install Docker if it is not already installed.

Docker installation guide:
https://docs.docker.com/get-docker/

Docker Compose (Optional)

If you plan to manage multi-container applications.

Docker Compose installation guide:
https://docs.docker.com/compose/install/

Step 1: Run the Ollama Container

Start the Ollama container by running the following command in your terminal:

docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

Explanation:

Parameter	Description
-d	Runs the container in detached mode (background)
-v ollama:/root/.ollama	Creates a persistent Docker volume for model storage
-p 11434:11434	Maps port 11434 from the container to the host machine
--name ollama	Assigns a name to the container

The volume ensures that models remain available even if the container is restarted.

Step 2: Run the Open WebUI Container

Next, start the Open WebUI container:

docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main

Explanation:

Parameter	Description
-d	Runs container in background
-p 3000:8080	Maps port 3000 on host to port 8080 in container
--add-host=host.docker.internal:host-gateway	Allows container to communicate with host services
-v open-webui:/app/backend/data	Creates persistent storage for Open WebUI
--name open-webui	Assigns container name
--restart always	Automatically restarts container if it stops

Once started, both containers will run independently.

Step 3: Access the Open WebUI Interface

Open your browser and navigate to:

http://localhost:3000

This will launch the Open WebUI interface, allowing interaction with the locally hosted LLM.

Step 4: Download a Language Model

To download a model inside the Ollama container, access the container terminal.

You can do this using:

Docker Desktop Exec tab
or via terminal:

docker exec -it ollama bash

Then run:

ollama run llama3.1

This command will:

Download the model

Initialize it

Make it available for use through the API

Alternative Lightweight Model (Optional)

If your system has limited hardware resources, you can use a smaller model:

ollama run phi

Smaller models require less memory and compute power.

Step 5: Verify the Model is Running

To verify that the model is working correctly, check the container logs:

docker logs ollama

You should see output indicating that the model has been loaded and is processing requests.

Once the model is loaded, it will appear automatically inside Open WebUI.

Step 6: Stop the Containers

When you are finished using the system, you can stop the containers with the following commands:

docker stop ollama open-webui
docker rm ollama open-webui

This will stop and remove both containers.

The stored models and configuration data will remain safe because they are stored in Docker volumes.

Troubleshooting
Port Already in Use

If ports are already occupied, modify the port mapping.

Example:

-p 11435:11434
-p 3001:8080

Then access:

http://localhost:3001
Check Container Logs

To diagnose issues:

docker logs ollama
docker logs open-webui
Low Memory Systems

If your machine does not have enough RAM to run larger models, consider using smaller models such as:

phi
mistral
tinyllama
Conclusion

You have successfully deployed a local AI environment using:

Docker

Ollama

Open WebUI

A local LLM model

This setup allows you to run and interact with language models locally without relying on external AI APIs.

Author

Muhammad Muazzain
Email: muhammadmuazzain07@gmail.com