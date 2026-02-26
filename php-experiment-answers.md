# PHP Lab Experiments — Separate Answers (1 to 15)

## 1) Install PHP, MySQL, and configure XAMPP/WAMP for PHP development

### Aim
Set up a local PHP + MySQL development environment.

### Steps (XAMPP)
1. Download and install **XAMPP**.
2. Open XAMPP Control Panel and start:
   - Apache
   - MySQL
3. Put project files in `htdocs` folder.
4. Run in browser: `http://localhost/your_project`.
5. Open phpMyAdmin: `http://localhost/phpmyadmin`.

### Verification
Create `htdocs/test.php`:
```php
<?php
phpinfo();
```
Open `http://localhost/test.php`. If PHP info appears, setup is complete.

---

## 2) Variable declaration, data types, and arithmetic operations

```php
<?php
$name = "Anfal";       // string
$age = 21;             // integer
$height = 5.8;         // float
$isStudent = true;     // boolean

$a = 20;
$b = 6;

echo "Name: $name <br>";
echo "Age: $age <br>";
echo "Height: $height <br>";
echo "Student: " . ($isStudent ? 'Yes' : 'No') . "<br><br>";

echo "Addition: " . ($a + $b) . "<br>";
echo "Subtraction: " . ($a - $b) . "<br>";
echo "Multiplication: " . ($a * $b) . "<br>";
echo "Division: " . ($a / $b) . "<br>";
echo "Modulus: " . ($a % $b) . "<br>";
```

---

## 3) Indexed, associative, multidimensional arrays + array functions

```php
<?php
$colors = ["Red", "Green", "Blue"]; // indexed
$student = ["name" => "Anfal", "age" => 21, "dept" => "CSE"]; // associative

$marks = [
    ["subject" => "PHP", "score" => 90],
    ["subject" => "DBMS", "score" => 88]
]; // multidimensional

// array functions
array_push($colors, "Yellow");
sort($colors);

$keys = array_keys($student);
$values = array_values($student);

print_r($colors);
echo "<br>";
print_r($keys);
echo "<br>";
print_r($values);
echo "<br>";
print_r($marks);
```

---

## 4) Contact form using `$_GET` and `$_POST`

### `contact.html`
```html
<form action="process.php" method="post">
  Name: <input type="text" name="name"><br>
  Email: <input type="email" name="email"><br>
  Message: <textarea name="message"></textarea><br>
  <button type="submit">Send</button>
</form>
```

### `process.php`
```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $name = $_POST['name'] ?? '';
    $email = $_POST['email'] ?? '';
    $message = $_POST['message'] ?? '';

    echo "Name: " . htmlspecialchars($name) . "<br>";
    echo "Email: " . htmlspecialchars($email) . "<br>";
    echo "Message: " . nl2br(htmlspecialchars($message));
}
```

To test `$_GET`, use URL like: `process.php?name=Anfal&email=a@mail.com` and read via `$_GET['name']`.

---

## 5) Use of `$_GET`, `$_POST`, `$_SERVER`, `$_SESSION`, `$_COOKIE`, `$_REQUEST`

```php
<?php
session_start();

// $_GET and $_POST
$getName = $_GET['name'] ?? 'Guest';
$postCity = $_POST['city'] ?? 'Unknown';

// $_SERVER
$method = $_SERVER['REQUEST_METHOD'];
$script = $_SERVER['PHP_SELF'];

// $_SESSION
$_SESSION['user'] = 'Anfal';

// $_COOKIE
setcookie('theme', 'dark', time() + 3600, '/');
$cookieTheme = $_COOKIE['theme'] ?? 'not set yet';

// $_REQUEST (merged input)
$requestVal = $_REQUEST['name'] ?? 'none';

echo "GET name: $getName<br>";
echo "POST city: $postCity<br>";
echo "Method: $method<br>";
echo "Script: $script<br>";
echo "Session user: " . $_SESSION['user'] . "<br>";
echo "Cookie theme: $cookieTheme<br>";
echo "REQUEST name: $requestVal<br>";
```

---

## 6) `include`, `require`, `include_once`, and autoloading

### `config.php`
```php
<?php
$siteName = "My PHP Lab";
```

### `main.php`
```php
<?php
include 'config.php';
echo $siteName . "<br>";

require 'config.php'; // must exist
include_once 'config.php'; // included only once
```

### Simple autoload example
```php
<?php
spl_autoload_register(function ($className) {
    include __DIR__ . '/classes/' . $className . '.php';
});

$user = new User(); // auto-loads classes/User.php
```

---

## 7) Simple class, objects, and access control

```php
<?php
class Student {
    public $name;
    protected $department;
    private $cgpa;

    public function __construct($name, $department, $cgpa) {
        $this->name = $name;
        $this->department = $department;
        $this->cgpa = $cgpa;
    }

    public function getCgpa() {
        return $this->cgpa;
    }
}

$s1 = new Student("Anfal", "CSE", 8.9);
echo $s1->name . "<br>";
echo $s1->getCgpa();
```

---

## 8) Inheritance, interfaces, method overriding, polymorphism

```php
<?php
interface Shape {
    public function area();
}

class Rectangle implements Shape {
    protected $w, $h;

    public function __construct($w, $h) {
        $this->w = $w;
        $this->h = $h;
    }

    public function area() {
        return $this->w * $this->h;
    }
}

class Square extends Rectangle {
    public function __construct($side) {
        parent::__construct($side, $side);
    }

    // overriding
    public function area() {
        return parent::area();
    }
}

function printArea(Shape $shape) { // polymorphism
    echo "Area: " . $shape->area() . "<br>";
}

printArea(new Rectangle(4, 5));
printArea(new Square(6));
```

---

## 9) File upload, read file, write file

### `upload.html`
```html
<form action="file.php" method="post" enctype="multipart/form-data">
  <input type="file" name="myfile">
  <button type="submit" name="upload">Upload</button>
</form>
```

### `file.php`
```php
<?php
if (isset($_POST['upload'])) {
    $target = 'uploads/' . basename($_FILES['myfile']['name']);
    if (move_uploaded_file($_FILES['myfile']['tmp_name'], $target)) {
        echo "Uploaded successfully.<br>";
    }
}

file_put_contents('log.txt', "File operation done\n", FILE_APPEND);

echo nl2br(file_get_contents('log.txt'));
```

---

## 10) Form validation + sanitization (email/password)

```php
<?php
$email = $_POST['email'] ?? '';
$password = $_POST['password'] ?? '';

$email = filter_var(trim($email), FILTER_SANITIZE_EMAIL);

$errors = [];
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $errors[] = 'Invalid email format';
}
if (strlen($password) < 8) {
    $errors[] = 'Password must be at least 8 characters';
}

if ($errors) {
    foreach ($errors as $e) echo $e . "<br>";
} else {
    echo "Valid input";
}
```

---

## 11) Login system using sessions and cookies

```php
<?php
// login.php
session_start();

$user = $_POST['username'] ?? '';
$pass = $_POST['password'] ?? '';

if ($user === 'admin' && $pass === 'admin123') {
    $_SESSION['logged_in'] = true;
    $_SESSION['username'] = $user;
    setcookie('last_login_user', $user, time() + 3600, '/');
    header('Location: dashboard.php');
    exit;
} else {
    echo "Invalid credentials";
}
```

```php
<?php
// dashboard.php
session_start();
if (empty($_SESSION['logged_in'])) {
    header('Location: index.html');
    exit;
}
echo "Welcome, " . htmlspecialchars($_SESSION['username']);
```

---

## 12) Connect to MySQL using MySQLi/PDO and perform CRUD

```php
<?php
$conn = new mysqli('localhost', 'root', '', 'labdb');
if ($conn->connect_error) die('Connection failed');

// CREATE
$conn->query("INSERT INTO users(name,email) VALUES('Anfal','a@mail.com')");

// READ
$result = $conn->query("SELECT * FROM users");
while ($row = $result->fetch_assoc()) {
    echo $row['id'] . ' - ' . $row['name'] . '<br>';
}

// UPDATE
$conn->query("UPDATE users SET name='Anfal S' WHERE id=1");

// DELETE
$conn->query("DELETE FROM users WHERE id=2");
```

---

## 13) Prepared statements in MySQLi (SQL injection prevention)

```php
<?php
$conn = new mysqli('localhost', 'root', '', 'labdb');
if ($conn->connect_error) die('Connection failed');

$name = $_POST['name'] ?? '';
$email = $_POST['email'] ?? '';

$stmt = $conn->prepare("INSERT INTO users(name, email) VALUES (?, ?)");
$stmt->bind_param("ss", $name, $email);

if ($stmt->execute()) {
    echo "Inserted safely";
} else {
    echo "Error: " . $stmt->error;
}

$stmt->close();
$conn->close();
```

---

## 14) Fetch MySQL data and display in HTML table

```php
<?php
$conn = new mysqli('localhost', 'root', '', 'labdb');
$result = $conn->query("SELECT id, name, email FROM users");

echo "<table border='1' cellpadding='8'>";
echo "<tr><th>ID</th><th>Name</th><th>Email</th></tr>";

while ($row = $result->fetch_assoc()) {
    echo "<tr>";
    echo "<td>{$row['id']}</td>";
    echo "<td>" . htmlspecialchars($row['name']) . "</td>";
    echo "<td>" . htmlspecialchars($row['email']) . "</td>";
    echo "</tr>";
}

echo "</table>";
```

---

## 15) Simple RESTful API in PHP (GET/POST + JSON)

### `api.php`
```php
<?php
header('Content-Type: application/json');

$method = $_SERVER['REQUEST_METHOD'];

if ($method === 'GET') {
    $data = [
        ['id' => 1, 'name' => 'Anfal'],
        ['id' => 2, 'name' => 'Riya']
    ];
    echo json_encode(['status' => 'success', 'data' => $data]);
}
elseif ($method === 'POST') {
    $input = json_decode(file_get_contents('php://input'), true);
    if (!$input || empty($input['name'])) {
        http_response_code(400);
        echo json_encode(['status' => 'error', 'message' => 'Name is required']);
        exit;
    }

    echo json_encode([
        'status' => 'success',
        'message' => 'User created',
        'received' => $input
    ]);
}
else {
    http_response_code(405);
    echo json_encode(['status' => 'error', 'message' => 'Method not allowed']);
}
```

Test:
- GET: `http://localhost/api.php`
- POST (JSON): use Postman with raw JSON `{"name":"Test User"}`
