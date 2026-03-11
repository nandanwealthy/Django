# Virtual Environment (Python / Django)

## What is a Virtual Environment?

A Virtual Environment is an isolated environment used to manage Python packages for a specific project.

It allows each project to have its own dependencies without affecting other projects.

## Why we use Virtual Environment?

- Avoid dependency conflicts between projects
- Keep project packages isolated
- Easy to manage project requirements
- Makes projects portable

Example:
One project may use Django 3.2 and another may use Django 5.0.

## Create and Activate Virtual Environment

```bash
python3 -m venv venv
source env/bin/activate
```
