# Hashtopolis Wiki

## Terminology

## Attention, we have created a new documentation. This outdated wiki will be removed soon and transferred to our new documentation, if not already done.

## Please visit our new page: https://www.docs.hashtopolis.org

In this manual and in Hashtopolis itself, we use several terms. So let's make them clear:

- **Agent**: A computer running a Hashtopolis client and Hashcat doing the cracking itself. 
- **Hashlist**: A list of hashes saved in the database. Hashlist can be TEXT, HCCAPX or BINARY with most hashlists being the first category. 
- **Task**: A specific attack. Every task has a command line defining how Hashcat will be executed. Files can be assigned to a task (wordlists, rules, ...). 
- **Supertask**: A grouped number of subtasks. This task itself is not really a task, it just puts all the subtasks together so they can be viewed as one "whole" task.
- **Subtask**: Is inside a supertask. It has the same properties like a normal task, except that it's priority is only relevant inside the supertask.
- **Keyspace**: Every task has a predefined key space which says how big set of keys will be searched. **Important note:** They keyspace shown on the UI is **NOT** indicative of the **ACTUAL** keyspace for a particular attack. To find out more about how the keyspace value is derived please see the [hashcat wiki.](https://hashcat.net/wiki/doku.php?id=frequently_asked_questions#what_is_a_keyspace)
- **Chunk**: A chunk is a part of a keyspace assigned to a specific agent. If a chunk times out, it (or its part) will be reassigned to next free agent.
- **Access Management**: This manages the access to functions and actions. It is used to apply a fine-grain access management.
- **Groups**: Used to separate hashlists/tasks/agents from each other if needed. It can be used to have separate independent user groups not interfering with each other.

## Setup

### Server

- [[Installation]]
- [[Uninstall]]

If you want to migrate/upgrade from an old Hashtopolis installation, see here: [[Migration/Update]]

### Client

**Note:** Currently it is not recommended to use the C# client because it's not fully up-to-date with the newest features on the server.

- [[Client-Prerequisites]]
- [[Registration]]

## Manual

- [Getting Started](Getting-Started)
- [Server](Server-Manual)
- [Client](Client-Manual)

## Documentations

- [Server API](https://github.com/s3inlc/hashtopolis/blob/master/doc/protocol.pdf)
- [User API](https://github.com/s3inlc/hashtopolis/blob/master/doc/user-api/user-api.pdf)
- [Changelog](https://github.com/s3inlc/hashtopolis/blob/master/doc/changelog.md)

### Some specific topics or general help

- [[Notifications]]
- [[Task creation guidelines]]
- [[Frequent Problems]]

## Detailed Explanations

Some very detailed explanations about some parts of Hashtopolis , what the idea behind them was and how they work.

* [[Cracker Binaries|Detailed-Explanation:-Cracker-Binaries]]
* [[Right Groups|Detailed-Explanation:-Right-Groups]]
* [[Groups|Detailed-Explanation:-Groups]]
* [[Hashcat Brain|Detailed-Explanation:-Hashcat-Brain]]
* [[Agent Binaries|detail-agent-binaries]]
* [[Config|detail-config]]