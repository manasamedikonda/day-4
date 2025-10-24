# Flask User Management REST API

A simple REST API built with Flask for managing user data with CRUD operations.

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/flask-user-api.git


# Install Flask
pip install flask

# Run the application
python app.py
```

The API will be available at `http://localhost:5000`

## 📋 Features

- ✅ Full CRUD operations (Create, Read, Update, Delete)
- ✅ RESTful design with JSON responses
- ✅ Input validation and error handling
- ✅ In-memory data storage
- ✅ Pre-loaded sample users for testing

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users` | Get all users |
| GET | `/users/<id>` | Get user by ID |
| POST | `/users` | Create new user |
| PUT | `/users/<id>` | Update user |
| DELETE | `/users/<id>` | Delete user |

## 💡 Usage Examples

### Create a User
```bash
curl -X POST http://localhost:5000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice Brown", "email": "alice@example.com", "age": 28}'
```

### Get All Users
```bash
curl http://localhost:5000/users
```

### Update a User
```bash
curl -X PUT http://localhost:5000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "John Updated", "age": 31}'
```

### Delete a User
```bash
curl -X DELETE http://localhost:5000/users/2
```

## 📊 Request & Response Format

**Required fields for POST:** `name`, `email`  
**Optional fields:** `age`

**Success Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30
  }
}
```

**Error Response:**
```json
{
  "success": false,
  "error": "User not found"
}
```

## 🧪 Testing

The app comes with 3 pre-loaded sample users. Test with:
- **curl** (command line)
- **Postman** (GUI)
- **Python requests** library

## 🛠️ Technologies

- Python 3.x
- Flask
- JSON

## 📁 Project Structure

```
flask-user-api/
├── app.py              # Main application
├── requirements.txt    # Dependencies
└── README.md          # Documentation
```

## 🔧 Configuration

Change port in `app.py`:
```python
app.run(debug=True, port=5000)  # Modify port here
```

## 📝 License

MIT License

---

**Made with ❤️ using Flask**
