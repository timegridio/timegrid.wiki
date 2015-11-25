# Unit Tests

    phpunit

# Integration Tests

1. Reset the database

   php artisan migrate:reset

   php artisan migrate --seed

2. Run the server

    php artisan serve

3. Run Selenium

> Replace the path and version you have

    java -jar /usr/local/bin/selenium-server-standalone-2.47.1.jar

4. Run integration tests

    phpunit tests/integration

# Code-Climate Coverage Report

https://codeclimate.com/github/alariva/timegrid/coverage