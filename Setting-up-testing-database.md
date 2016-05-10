# Introduction

This page will guide you to setup your testing database to be able to run [PHPUnit](https://phpunit.de/), for development.

## Prerequisites

Make sure you have already installed timegrid and updated composer packages with `--dev` parameter.

## Steps

From your command-line, access to the *mysql prompt*.

    mysql -u root -p

Create a database called `testing_timegrid`:

    CREATE DATABASE testing_timegrid;

Create a user with the same name:

    CREATE USER 'testing_timegrid'@'localhost' IDENTIFIED BY 'testing_timegrid';

Grant all permissions:

    GRANT ALL PRIVILEGES ON `testing_timegrid`.* TO 'testing_timegrid'@'localhost';

Logout from *mysql prompt*

***Ctrl + D***

From your command-line, run the migrations:

    php artisan migrate --database=testing

You should be ready to run unit tests with **phpunit**:

    vendor/bin/phpunit

## Test Coverage

You will find the [current test coverage status on CodeClimate](https://codeclimate.com/github/timegridio/timegrid/coverage?sort=covered_percent&sort_direction=desc)

## Generating local test coverage report

To generate your own local report you need to enable [xdebug](https://xdebug.org/) and enable the `logging` directive on [`phpunit.xml`](https://github.com/timegridio/timegrid/blob/master/phpunit.xml#L12)

The reports will be generated on `build/logs/`