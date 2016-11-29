```
1) SyncICalTest::it_syncs_ical_for_all_businesses
Mockery\Exception\InvalidCountException: Method sync() from Mockery_0_App_TG_Availability_ICalSyncService should be called
 exactly 1 times but called 2 times.
```

Make sure that your testing database is clean:

```
php artisan migrate:refresh --database=testing
php artisan db:seed --database=testing
```