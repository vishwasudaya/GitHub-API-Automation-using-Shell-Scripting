
# GitHub API Automation using Shell Scripting

## Project Overview
This project automates the process of retrieving GitHub repository collaborators using Bash scripting and GitHub REST API.

## Technologies Used
- Linux (Ubuntu)
- Bash Shell Scripting
- GitHub REST API
- cURL
- jq
- AWS EC2

## Project Functionality
- Connects to GitHub REST API.
- Retrieves repository collaborator information.
- Filters users with read access.
- Displays collaborator usernames.

## Execution

```bash
chmod 755 list-users.sh

./list-users.sh OWNER REPOSITORY
```

Example:

```bash
./list-users.sh vishwasudaya internshipProject
```

## Security
GitHub authentication token is provided through environment variables and should never be committed to the repository.

## Learning Outcomes
- Linux shell scripting
- REST API integration
- JSON processing using jq
- Linux automation

