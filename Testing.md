# Unit Tests

    phpunit

# Integration Tests

    # Reset the database

    php artisan migrate:reset
    php artisan migrate --seed

    # Run the server
    # (In another console)

    php artisan serve

    # Run Selenium
    # (In another console)
    # (Replace the path and version you have)

    java -jar /usr/local/bin/selenium-server-standalone-2.47.1.jar

    # Run Tests

    phpunit tests/integration

# Code-Climate Coverage Report

https://codeclimate.com/github/alariva/timegrid/coverage