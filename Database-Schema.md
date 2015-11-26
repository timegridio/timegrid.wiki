# Database Schema

For comprehension purpose the simplified Entity Relationship Diagram is provided:

![Simplified Schema ERD](http://i.imgur.com/oQn0Ua6.png)

Remember that you can locate the schema definition in the [migrations directory](https://github.com/alariva/timegrid/tree/development/database/migrations)

## Update

A foreign key `appointments.vacancy_id` referring to `vacancy.id` [was added](https://github.com/alariva/timegrid/blob/development/database/migrations/2015_11_24_191838_add_vacancy_id_column_to_appointments_table.php) in order to know the published availability that holds certain appointments.

