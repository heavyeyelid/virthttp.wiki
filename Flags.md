# Power management flags

| Action	| Flags	|
| ------	| -----	|
| destroy	| _default, graceful_	|
| reboot	| _see shutdown flags_	|
| reset	| _N/A_	|
| resume	| _N/A_	|
| shutdown	| _default, acpi\_power\_btn, guest_agent, initctl, signal, paravirt_	|
| start	| _none, paused, autodestroy, bypass\_cache, force_boot, validate_	|
| suspend	| _N/A_	|

N.B. : If wrong flag specified, API will return an "Invalid flag" error.