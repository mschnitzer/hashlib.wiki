## Login via PHP
Most control panels are written in PHP. So it's necessary to know, how to hash the user inputs properly. For this example, we use the hashing algorithm `sha512` with the salting function and a MySQL database connection.

```php
<?php
 $mysqli = mysqli_init();
 $mysqli->real_connect('127.0.0.1', 'user', 'password', 'database');

 // read the salt and the hashed password for a user
 $res = $mysqli->query("SELECT password, salt FROM users WHERE username = 'mschnitzer';");
 if ($res->num_rows) {
     // store the entered password from the user in the $password variable
     $password = $_POST['password'];
     
     // fetch the hashed password and the salt from user 'mschnitzer'
     $row = $res->fetch_object();
     $db_password = $row->password;
     $db_salt = $row->salt;
     
     // hash the entered password with the salt from the database
     $salt = hash('sha512', $db_salt.$password);

     // compare the two hashed passwords
     if (hash_equals($db_password, $salt)) {
         echo 'success';
     }
     else {
         echo 'fail';
     }
 }
?>
```

Why we append the database salt to the entered password, is explained here: https://github.com/mschnitzer/hashlib/wiki/How-does-the-salting-work%3F