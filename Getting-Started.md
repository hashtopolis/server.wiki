Getting Started with a clean install of Hashtopolis

- **Configure Hashcat** You will need to add a Hashcat Release as a Cracker Binary which will then be automatically downloaded and used by the agents.

- **Configure Server** Check the configuration settings in ```Config -> Server``` and customize to your needs.

- **Groups** If you plan to manage multiple permission groups you will need to create these to later assign users and agents to them.

- **Add files** If you are planning to run tasks with wordlists/rules you need to add them in the ```Files``` section.

- **Add a hashlist** You can upload your very first hashlist in the ```Hashlist``` section.

- **Register an agent** To register an agent, create a voucher, download the binary from the ```Agents -> New Agent``` page, run it on a compute machine and enter the URL to connect to the server, followed by a valid voucher to register the client to the server. See [Client Prerequisites and Installation](https://github.com/s3inlc/hashtopolis-agent-python)

- **Adjust Permissions** By default, agents are in an "Untrusted" state. By default, files are marked as secret. If an untrusted agent is assigned to a task that contains files which are marked as secret the agent will not start work on the task. The agent will need to be marked as trusted or the file will need to be marked as not secret in order for work to begin.

- **Start Cracking** After you registered all your agents, Created a task(s), and Set the task(s) priority to greater than 0. lean back grab a (Coffee|Beer) and wait for cracks ;)