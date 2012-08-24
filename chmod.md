### Common

    chmod 777 <file>           # All permissions for everyone
    chmod 755 <file>           # 
    chmod 644 <file>           # User gets read/write, Group and User get read

    chmod -r u+rX <file>       # Recursively give User read on everything, executable on directories
                               # (Note: Executable on directories allows people to cd into them)
### Key

Numbers

    1                          # execute
    2                          # write
    3                          # execute + write 
    4                          # read                       (common)
    5                          # execute + read             (common)
    6                          # write + read 
    7                          # all                        (common)

Types

    u                          # User
    g                          # Group
    o                          # Other

### More Examples

    chmod u+rw <file>          # User read and write
    chmod u=rw,go= <file>      # For a happy OpenSSH key!