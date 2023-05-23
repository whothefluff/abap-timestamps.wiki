# Overview

Welcome to the documentation for the `ZIF_TIMESTAMP` ABAP interface. This interface is used to manage timestamps of type `p` in the form `yyyymmddhhmmss.sssssss`. This document provides a description of each method within the interface. Note that this interface assumes all timestamps are in UTC.

## Internal Types

1. `t_value` of type `xsddatetime_long_z`: This internal type represents the full timestamp value including milliseconds.
2. `t_short_value` of type `xsddatetime_z`: This internal type represents the timestamp value without milliseconds.

## Methods

### `value`
This method returns the value of the timestamp as is. 

_Returns:_ `r_value` of type `zif_timestamp=>t_value`.

### `valid_value_or_error`
This method returns the value of the timestamp if it's valid. If the timestamp is not valid, an error is thrown.

_Returns:_ `r_valid_value` of type `zif_timestamp=>t_value`. 

_Raises:_ `zcx_timestamp`.

### `valid_value_or_fallback`
This method returns the value of the timestamp if it's valid. If the timestamp is not valid, a fallback value is returned (which may in turn be also invalid).

_Parameters:_ `i_fallback` of type `zif_timestamp=>t_value`.

_Returns:_ `r_valid_value` of type `zif_timestamp=>t_value`.

### `short_value`
This method returns the timestamp value as is but without milliseconds.

_Returns:_ `r_short_value` of type `zif_timestamp=>t_short_value`.

### `valid_short_value_or_error`
This method returns the short value of the timestamp if it's valid. If the timestamp is not valid, an error is thrown.

_Returns:_ `r_valid_short_value` of type `zif_timestamp=>t_short_value`.

_Raises:_ `zcx_timestamp`.

### `valid_short_value_or_fallback`
This method returns the short value of the timestamp if it's valid. If the timestamp is not valid, a fallback value is returned (which may in turn be also invalid).

_Parameters:_ `i_fallback` of type `zif_timestamp=>t_short_value`.

_Returns:_ `r_valid_short_value` of type `zif_timestamp=>t_short_value`.

### `check`
This method throws an error if the timestamp is not valid.

_Returns:_ `r_self` of type reference to `zif_timestamp`.

_Raises:_ `zcx_timestamp`.

### `is_valid`
This method returns `true` if the timestamp is valid.

_Returns:_ `r_is_valid` of type `xsdboolean`.

### `to_date`
This method creates a new date from the timestamp and returns it. The date is converted to the provided time zone.

_Parameters:_ `i_timezone` of type reference to `zif_time_zone`.

_Returns:_ `r_timestamp_date` of type reference to `zif_date`.

_Raises:_ `zcx_timestamp` and `zcx_time_zone`.

There are additional `to_date` methods that convert the date to different time zones, such as UTC, the system time zone, the default time zone, the time zone of the current user, the time zone of a provided user, the time zone of a provided country, the time zone of a provided country-region, and the time zone of a provided country-ZIP code. These methods function similarly to `to_date`, but with the specified time zone conversion.

### `to_time`
This method creates a new time from the timestamp and returns it. The time is converted to the provided time zone.

_Parameters:_ `i_timezone` of type reference to `zif_time_zone

### `to_time_for_utc_tz`
This method creates a new time from the timestamp and returns it. The time is converted to UTC.

_Returns:_ `r_timestamp_time` of type reference to `zif_time`.

_Raises:_ `zcx_timestamp` and `zcx_time_zone`.

The `to_time` methods similar to `to_date` methods are also available in this interface. These methods convert the time to different time zones, such as the system time zone, the default time zone, the time zone of the current user, the time zone of a provided user, the time zone of a provided country, the time zone of a provided country-region, and the time zone of a provided country-ZIP code. These methods function similarly to `to_time`, but with the specified time zone conversion.

Please note that each implementation may choose a different default time zone. Also, the error `zcx_timestamp` is thrown for invalid timestamps and `zcx_time_zone` for invalid time zones.