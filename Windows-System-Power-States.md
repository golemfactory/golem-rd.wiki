[System Power States](https://msdn.microsoft.com/en-us/library/windows/desktop/aa373229(v=vs.85).aspx)

| Power State   | ACPI State  | Description |
| --------------|-------------|-------------|
| Working       | S0          | fully usable|
| Modern Standby| S0 low-power|             |
| Sleep         | S1, S2, S3  | the system saves the volatile memory 
| Hibernate     | S4          | the system saves the contents of volatile memory to a hibernation file 
| Sort Off      | S5          | state is compromised of a full shutdown and boot cycle 
| Mechanical Off| G3          | completely off, full reboot needed |