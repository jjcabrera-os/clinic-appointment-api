# Clinic Appointment API

This project is a simple Clinic Appointment API built using FastAPI and Docker.

## Laboratory Context

This project was developed in an offline Windows 11 laboratory environment.

Python was not installed directly on the computer. THe application was executed using Docker and a prebuilt Docker image named clinic-fastapi-base:1.0

## Features

- Create clinic appointments
- View all appointments
- View one appointment
- Update appointment details
- Cancel appointments

## Technologies Used

- Python
- FastAPI
- Docker
- Git

## How to Run

docker compose up -- build
Open http://localhost:8000/docs.

### Why there is no real logout endpoint and how logout would work in a production token-based system.
Because bearer tokens are stateless, the server doesn't actually keep a login session open in its memory. That means there's no real active session to "log out" of. 

To log out, the user's browser (or client app) just deletes the token from its own memory so it stops sending it to the server. In real-life production apps, tokens are set to just expire automatically after a few minutes, or the server keeps a strict "blacklist" of deleted tokens to stay secure.