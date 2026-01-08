# Mini Server Project (Day 7)

## Overview
This is a mini Linux server simulation built in WSL Ubuntu. 
It demonstrates file management, logging, processes, and running a local web server.

## Project Structure
mini_server/
├── logs/             # Stores server logs
│   └── server.log
├── private/          # Private configs
│   └── config.txt
└── public/           # Publicly accessible files via web server

## Steps Completed
1. Created project folder and subfolders: logs, public, private
2. Created and secured config file: private/config.txt
3. Created server logs: logs/server.log
4. Ran a local web server using Python
5. Monitored logs and tested server responses
6. Managed foreground and background processes
7. Used grep, tail, and pipes to analyze logs

## Commands Used
- Navigation: `cd`, `ls`, `tree`
- File management: `mkdir -p`, `cat <<EOL`, `chmod`, `nano`
- Networking: `curl`, `ss -tuln`
- Processes: `python3 -m http.server`, `jobs`, `kill`, `fg`, `bg`
- Logs: `grep`, `tail -f`, `less`

## Key Concepts Learned
- Linux permissions and sudo
- Foreground & background processes
- Monitoring logs in real-time
- Basic networking and ports
- Organizing server files and folders


