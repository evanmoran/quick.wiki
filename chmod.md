Change access control of the file or directory.

### Common

    chmod 600 <file>           # .ssh files. User gets r/w
    chmod 700 <directory>      # .ssh directory for aws. User gets r/w/x. 
    chmod 644 <file>           # User gets read/write, Group and User get read
    chmod 755 <file>           # User gets read/write/execute. Others get read/execute
    chmod -R u+rX <directory>  # Recursively give User read on everything, execute on directories
                               # (Note: Execute on directories allows people to cd into them)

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