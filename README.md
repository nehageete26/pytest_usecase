# Pytest Comprehensive Test Suite 🧪

A complete pytest testing project demonstrating best practices in unit testing with 43 passing tests.

## Features

- **Math Utilities**: Addition, subtraction, multiplication, division, factorial, prime checking
- **String Utilities**: Palindrome detection, word counting, email validation, string transformations
- **Shopping Cart**: E-commerce cart operations with discount calculations
- **JSON Parsing**: User data validation and parsing

## Project Structure

```
pytest_usecase/
├── app.py              # Main application with tests
├── .gitignore          # Git ignore file
├── README.md           # This file
└── requirements.txt    # Python dependencies
```

## Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/pytest_usecase.git
cd pytest_usecase
```

2. Create virtual environment
```bash
python -m venv .venv
.venv\Scripts\activate  # On Windows
# or
source .venv/bin/activate  # On macOS/Linux
```

3. Install dependencies
```bash
pip install -r requirements.txt
```

## Running Tests

```bash
pytest app.py -v
```

### Test Results
- **Total Tests**: 43
- **Status**: ✅ All Passed
- **Execution Time**: 0.33 seconds

## Test Coverage

| Module | Tests | Status |
|--------|-------|--------|
| MathUtils | 16 | ✅ PASSED |
| StringUtils | 9 | ✅ PASSED |
| ShoppingCart | 10 | ✅ PASSED |
| JSONParsing | 4 | ✅ PASSED |

## Code Examples

### Math Operations
```python
from app import MathUtils
result = MathUtils.add(5, 3)  # 8
```

### String Utilities
```python
from app import StringUtils
is_valid = StringUtils.is_valid_email("user@example.com")  # True
```

### Shopping Cart
```python
from app import ShoppingCart
cart = ShoppingCart()
cart.add_item("Apple", 1.50, 3)
total = cart.total()  # 4.50
```

## Contributing

Feel free to fork this repository and submit pull requests for improvements.

## License
 
 Feel free to use this project however you like!

 ## Author 

 Neha Geete 
