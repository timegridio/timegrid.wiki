# Concierge

## makeReservation()

```
makeReservation:request(
  User $issuer : 
  Business $business : 
  Contact $contact : Defaults to issuer-business-contact if omitted
  Service $service : Defaults to first-found business-service if omitted
  Carbon $datetime
  { 
    $date Defaults to business-preference if omitted
    $time Defaults to business-preference if omitted
  }
)
```