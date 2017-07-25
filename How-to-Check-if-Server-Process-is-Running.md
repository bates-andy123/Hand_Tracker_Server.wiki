1. If you haven't already, install `lsof` by running `sudo apt-get install lsof`
2. Run the following: `lsof -i:<port>`, where `<port>` is replaced with the port you want to check
3. If you want to kill a server process, then type `kill -9 <pid>`, where `<pid>` is the PID of the server process you want to kill (found by running the command in step 2).