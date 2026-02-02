---
name: initialize-fullstack
description: Initilize a fullstack (vite frontend + python backend) repository for the user's liking.
---

## Instructions:

1. Initilize directories: Begin by ensuring that `frontend/` and `backend/` folders are present in the directory that you are starting from. If the folder you are in does not look like a new project folder (rather, and existing folder with contents in them), create a new directory for the project with a corresponding name.

2. Initilize `git`: Ensure the directory is a git repository. Ensure a `.gitignore` is present. Do not add anything to the git ignore yet.

3. Initilize `backend`: Use `uv` package manager to initilize the backend repository. **IMPORTANT: YOU MUST USE UV FOR ALL PYTHON PACKAGE MANAGEMENT GOING FORWARD**
    - Ensure Python version is >=3.12
    - Ensure `pyproject.toml` has a description, proper python version, and author.
    - Initilize `.venv` with `uv`. ADD `backend/.venv` TO GITIGNORE.
    - Install FastAPI (`uv add "fastapi[standard]"`)
    - Configure IDE settings. Add the following contents to `.vscode/settings.json`:
    ```json
    {
        "python.defaultInterpreterPath": "${workspaceFolder}/backend/.venv/bin/python",
        "python.terminal.activateEnvironment": true
    }
    ```

4. Initilize `frontend`: Inside of `frontend`, initilize a Vite project using `npm create vite@latest`. **IMPORTANT: FOLLOW THE INSTRUCTIONS FOUND AT https://ui.shadcn.com/docs/installation/vite TO PROPERLY CONFIGURE shadcn/ui COMPONENT LIBRARY**

5. Add Dockerfiles for `backend/` and `frontend/`.
- For backend, use a slim image found here: https://docs.astral.sh/uv/guides/integration/docker/#available-images
- For frontend, configure the Docker build into 2 steps, a build phase, then a slim runtime stage to reduce container image size. **Use a recent node alpine Docker image.**

6. Create a `docker-compose.yaml` to be able to spin up the project.

6. Sanity check. 
- In the frontend, add a simple shadcn/ui Button component in the index. 
- In the backend, create an API route in the FastAPI application called `ping`, which returns a simple `pong`.
-  In the frontend, have the button make an API request to `/ping`, show the results of the response in the interface.


Ensure all steps are completed. The project is now initialized.