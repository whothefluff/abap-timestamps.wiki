# Overview
The ZIF_TIMESTAMP_FACTORY interface is used to create instances of the ZIF_TIMESTAMP interface.

## Methods

### CURRENT
This method creates a UTC timestamp using the system's current date and time. The precision of the decimal places for the generated timestamp depends on the hardware (processor) of the host computer of the current AS instance. Resolutions in the one-digit or two-digit microsecond range are realistic.

### NULL
The NULL method returns a null value timestamp.

### INITIAL
The INITIAL method returns a timestamp with an initial value.

### MIN
This method returns a timestamp with the minimum value allowed.

### MAX
The MAX method returns a timestamp with the maximum value allowed.

### FROM
The FROM method creates a UTC timestamp from the provided date, time, and timezone.

### FROM_UTC_TZ
This method creates a UTC timestamp from the provided date and time. The timezone of the provided date and time is assumed to be UTC.

### FROM_DEFAULT_TZ
The FROM_DEFAULT_TZ method creates a UTC timestamp from the provided date and time. The timezone of the arguments is assumed to be the default. Each implementation may choose a different timezone as the default.

### FROM_SYSTEM_TZ
This method creates a UTC timestamp from the provided date and time. The timezone of the arguments is assumed to be that of the system.

### FROM_USER_TZ
The FROM_USER_TZ method creates a UTC timestamp from the provided date and time. The timezone of the arguments is assumed to be that of the provided user.

## Error Handling
All the methods may raise an exception of type `zcx_timestamp` if there's an error during their execution. Additionally, the methods `FROM`, `FROM_UTC_TZ`, `FROM_DEFAULT_TZ`, `FROM_SYSTEM_TZ`, and `FROM_USER_TZ` may also raise an exception of type `zcx_time_zone` if there's an error with the timezone parameter.