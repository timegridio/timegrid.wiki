# Responsibility Chain for requests

> DRAFT

## makeReservation() Request

  makeReservation @business-slug [:service-slug] [contact-email] [date] [time] [--notes]

  makeReservation @tom-garage :car-fix alariva@timegrid.io tomorrow --noisy engine

### Controller Layer

> Layer not yet implemented

- Check that Auth is either (business owner) or (business subscribed contact)
- Call command `makeReservation`

### Command Interpreter Layer

> Layer not yet implemented

- get the business by slug
- get the business.service by slug (If not specified, load default)
- get the target contact by email address (If not specified, assume issuer User)
- parse the date (If not specified, load business preference, else 'tomorrow')
- parse the time (If not specified, load business preference, else 'unknown' )
- Call Service `makeReservation`
- return response(status, appointment)

### Concierge Service Layer

- retrieve vacancies for (business,service,date,time)
- check for availability
- attempt appointment generation
- validate duplication
- save appointment
- return response(status, appointment)

## Availability Service Layer

- find Vacancy
- calculate current capacity from bookings
- return vacancy