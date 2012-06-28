### Common

    chmod 777      # All permissions for everyone
    chmod 755      # 
    chmod 644      # User gets read/write, Group and User get read

    chmod -r u+rX  # User gets read on everything, executable on directories (gives you ls/cd)
    
### Key

    1              # execute
    2              # write
    3              # execute + write 
    4              # read                       (common)
    5              # execute + read             (common)
    6              # write + read 
    7              # all                        (common)