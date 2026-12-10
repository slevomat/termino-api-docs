Changes to API and its documentation

### 2026

#### 10. 12. 2026
 - Added `minimalAdvanceBookingDays` booking restriction to [BookingRestriction](#tag/schemas) - bookings starting in given interval have to be made at least this many days before the stay start date.

#### 4. 3. 2026
 - Fixed discrepancy between money representation in planning and reservation data. All prices is now represented as decimal strings with dot as decimal separator (e.g., "100.00" for one hundred).

#### 29. 1. 2026
 - Added support for synchronization of rates, prices and booking restrictions via [/planning-update](#tag/Termino-endpoints/operation/planning-update) and [/planning](#tag/PMSCM-endpoints/operation/planning) endpoints

### 2023

#### 2. 11. 2023
 - Added children ages and bed entitlement to reservation data (`reservation.children`)
 - Added meal plan to reservation data (`reservation.meal`)
 - Added e-mail address to reservation data (`reservation.contact.email`)
 - Deprecate `occupations` and `occupations-update` endpoints to be used for blockages. Use capacities instead.
 - Deprecate `rooms` parameter from RoomType structure. Only `roomCount` parameter is now needed to define room type structure
 - Deprecate `roomId` parameter from Occupation and Reservation structure. Only `roomTypeId` parameter is now needed to define occupation

### 2021

#### 24. 11. 2021
 - Deprecate checkIn, checkOut and url parameters from hotel structure

### 2020

#### 9. 1. 2020
 - Initial release
