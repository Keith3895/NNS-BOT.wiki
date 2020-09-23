# Commands  
Here's the list of NNS-bot commands.

#### Contents of the table  
**Name**: The name of the command  
**Description**: A brief explanation of the purpose of the command  
**Usage**: The arguments/options that the command takes in parameters  
**Cooldown**: The time that must elapse between each command so that it can be executed again by the user

### General (1 command)

| Name             | Description                                                       | Usage                          | Cooldown  |
| ---------------- | ----------------------------------------------------------------- | ------------------------------ | --------- |
| **help**         | Help command that acts as a man document to list all the commands ant their functions | !nns.help [command]| 1 seconds |
| **ping**         | ping command is used to ping the bot server to check if the bot connection is made | !nns.ping [args]| 0 seconds |

### Jira (1 command)

| Name             | Description                                                       | Usage                          | Cooldown  |
| ---------------- | ----------------------------------------------------------------- | ------------------------------ | --------- |
| **Status**       | Gets the status and a summary of the bug/ticket that is raised on jira. | !nns.status [ticket-ref] | 3 seconds |
| **Assist**       |  Searches for the issue/story/task raised on jira, If no issues found will ask user to raise a ticket on Jira | !nns.assist [description] or [ticket-ref] | 5 seconds |