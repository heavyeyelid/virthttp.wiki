# Domains
## Power management flags

| Action	| Flags	|
| ------	| -----	|
| destroy	| _graceful_	|
| reboot	| _see shutdown flags_	|
| reset	| _N/A_	|
| resume	| _N/A_	|
| shutdown	| _acpi\_power\_btn, guest_agent, initctl, signal, paravirt_	|
| start	| _paused, autodestroy, bypass\_cache, force_boot, validate_	|
| suspend	| _N/A_	|

These flags can be a _string_, or an _array of strings_ to combine flags.

N.B. : If wrong flag specified, API will return an "Invalid flag" error.

## Status flags

| Flag | Corresponding integer | Description |
| ---- | --------------------- | ------------ |
| No State | 0 | no state |
| Running | 1 | the domain is running |
| Blocked | 2 | the domain is blocked on resource |
| Paused | 3 | the domain is paused by user |
| Shutting down | 4 | the domain is being shut down |
| Shutoff | 5 | the domain is shut off |
| Crashed | 6 | the domain is crashed |
| Power Management Suspended  | 7 | the domain is suspended by guest power management |