# Date factory

The `ZIF_DATE_FACTORY` interface provides a set of methods for creating date objects in different contexts and based on different inputs. This interface is part of the ABAP Timestamps library.

## Methods

### NULL
The `NULL` method returns a null date object. This object has no value.

### INITIAL
The `INITIAL` method returns a date object initialized to the initial date.

### MIN
The `MIN` method returns a date object initialized to the minimum date allowed.

### MAX
The `MAX` method returns a date object initialized to the maximum date allowed.

### FROM_TIMESTAMP
The `FROM_TIMESTAMP` method creates a new date object from a timestamp and a specified time zone.

### FROM_TIMESTAMP_TO_UTC_TZ
The `FROM_TIMESTAMP_TO_UTC_TZ` method creates a new date object from a timestamp using the UTC time zone.

### FROM_TIMESTAMP_TO_DEFAULT_TZ
The `FROM_TIMESTAMP_TO_DEFAULT_TZ` method creates a new date object from a timestamp using the default time zone.

### FROM_TIMESTAMP_TO_SYSTEM_TZ
The `FROM_TIMESTAMP_TO_SYSTEM_TZ` method creates a new date object from a timestamp using the system time zone.

### FROM_TIMESTAMP_TO_USER_TZ
The `FROM_TIMESTAMP_TO_USER_TZ` method creates a new date object from a timestamp using a user-specific time zone.

### FROM_TIMESTAMP_TO_CURR_USER_TZ
The `FROM_TIMESTAMP_TO_CURR_USER_TZ` method creates a new date object from a timestamp using the current user's time zone.

### FROM_TIMESTAMP_TO_COUNTRY_TZ
The `FROM_TIMESTAMP_TO_COUNTRY_TZ` method creates a new date object from a timestamp using a country-specific time zone.

### FROM_TIMESTAMP_TO_CTRY_REGN_TZ
The `FROM_TIMESTAMP_TO_CTRY

### REGN_TZ` method creates a new date object from a timestamp using a region-specific time zone within a country.

### FROM_TIMESTAMP_TO_CTRY_ZIP_TZ
The `FROM_TIMESTAMP_TO_CTRY_ZIP_TZ` method creates a new date object from a timestamp using a zip code-specific time zone within a country.

### FROM_TIMESTAMP_V2
The `FROM_TIMESTAMP_V2` method creates a new date object from a version 2 timestamp and a specified time zone.

### FROM_TIMESTAMP_TO_UTC_TZ_V2
The `FROM_TIMESTAMP_TO_UTC_TZ_V2` method creates a new date object from a version 2 timestamp using the UTC time zone.

