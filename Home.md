#Welcome to the RemysFuntimeRepo wiki!

This is a project in collaboration with Group 1 and 8.

##Group 2 Members
- Kyra Koch
- TJ Wills
- Andrew Criminski
- Dalton Randal

##To Run the Code

###Client Command:

`./robotClient <IP_address/hostname> <port> <robot_id> <length of a side> <number of sides>`
- robot_id is usually 1 (according to Remy in class)
- IP is loopback address so 127.0.0.1, but can be a different IP. Only use one: either IP _or_ hostname
- 4 <= N <= 8

###Server Command:
`./robotServer <port> <IP_address/hostname> <robot_id> <image_id>`
- port is the same as the client
- IP is 158.85.106.197, only use one: either IP _or_ hostname
- robot_id is normally 1
- image_id is normally 1