# General Headers
## Header No.1
### Msg-Definition
| Name  | Value | Comment |
| ----- | ---- | --- |
|Type|   Definition||
|Arch|1||
|Number|0||
|Local Number|0|
|Fields|6|
|Message-Type|file_id|Well known datatype in FIT SDK, no further inspection|

### Message
| Name  | Value | Comment |
| ----- | ---- | --- |
|Type|   Message||
|Message-Type|file_id||
|References Local Number|0|
|Fields|6|
|Field "type"|34|
|Field "manufacturer"|1|
|Field "garmin_product"|65534|
|Field "time_created"|Seconds since 1990-01-01 00:00:00|
|Field "serial_number"|1|
|Field "number"|1|


## Header No.2
### Msg-Definition
| Name  | Value | Comment |
| ----- | ---- | --- |
|Type|   Definition||
|Arch|1||
|Number|49||
|Local Number|1|
|Fields|2|
|Message-Type|file_creator|Well known datatype in FIT SDK, no further inspection|

### Message
| Name  | Value | Comment |
| ----- | ---- | --- |
|Type|   Message||
|Message-Type|file_creator||
|References Local Number|1|
|Fields|2|
|Field "hardware_version"|0|
|Field "software_version"|0|

# Segment Metadata
## Header No.1 - Name, Length, UID
### Msg-Definition
| Name  | Value | Comment |
| ----- | ---- | --- |
|Type|   Definition||
|Arch|1||
|Number|148||
|Local Number|2|
|Fields|6|
|Message-Type|segment_meta_general|Type "invented" by me :)|
|Field 0|num: 3; size=1; type=0|Purpose currently unknown, but is always the same|
|Field 1|num: 0; size=[Length of Segment-Name incl. \0]; type=7|Length always matches Segment-Name (unicode)length+1|
|Field 2|num: 4; size=4; type=134|
|Field 3|num: 2; size=1; type=0|
|Field 4|num: 1; size=33; type=7|Length of the Segment UID|
|Field 5|num: 6; size=1; type=2|

### Message
| Name  | Value | Comment |
| ----- | ---- | --- |
|Type|   Message||
|Message-Type|segment_meta_general||
|References Local Number|2|
|Fields|6|
|Field "field 0"|0|
|Field "software_version"|0|

## Opponent Timings
## Segment Information

# Segment Timing Data