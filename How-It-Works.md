# How It Works

## Dictionary

### Models

  * **User**: (aka. credentials) Is a representation of an actual web user that can log-in to the application.
  * **Business**: (aka. venue, professional, service provider, commerce) Is a representation of a person or place that provides a **Service** to *customers*.
  * **Contact**: (aka. customer profile) Is the representation of a *customer* that *belongs to* a **business** but *may* or *may not* be owned by a **User**. It is a contact (as of an address-book item) profile with contact information.
  * **Service**: Is the representation of a *service* provided by a **business**, which requires a previous *reservation* of date and time to be *served*.
  * **Appointment**: (aka. reservation, booking) Is the representation of a *reservation* of *date and time* for a **service** provided to a **contact** by a **business**.
  * **Vacancy**: (aka. availability, free slot) Is the representation of a *block of time* that is *available* for being *reserved* under certain conditions.