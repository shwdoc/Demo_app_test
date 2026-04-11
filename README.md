# Welcome
## to Github Pages

2.  **Install dependencies**
    Install the required Python packages:
    ```bash
    pip install -r requirements.txt

## API Usage

- **Health Check**: `GET http://127.0.0.1:8000/`
- **Signup**: `POST http://127.0.0.1:8000/signup` (Body: `{"email": "user@example.com", "password": "securepassword"}`)
- **Login**: `POST http://127.0.0.1:8000/login` (Form Data: `username=user@example.com&password=securepassword`)
- **Protected Profile**: `GET http://127.0.0.1:8000/me` (Header: `Authorization: Bearer <JWT_TOKEN>`)

## Interactive Documentation

Once the server is running, you can access the interactive Swagger UI documentation at:
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

## License
This project is released under the Public Domain.

