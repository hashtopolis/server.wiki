# Get Started

## Initial Configuration

Adjust the configuration variables to your need:

- **Agenttimeout** How long will agent ask for work if there was none last time Default:30
- **Benchtime** How long should hashcat benchmark each agent in (seconds) Default:30
- **Chunktime** Default chunk time how long should each chunk take to complete in (seconds) Default:600
- **Chunktimeout** How long does the chunk need to be inactive, before considered timed out in (seconds) Default:30
- **Emailaddr** Email to send Notifications to Default:0
- **Emailerror** Email agent errors to the set email address Default:0
- **Emailhldone** Email when a hashlist is completed Default:0
- **Emailtaskdone** Email when a tasks is completed Default:0
- **Fieldseparator** Default field separator for data import/export Default:":"
- **HashlistAlias** Identifier used to tell the client the name and location of the hashlist. Default:#HL#
- **Statustimer** How often should agent report its status during cracking in (seconds) Default:5
- **Timefmt** Date/time format to display in admin (see PHP function date() for this)

## Users

One of the largest differences between hashtopus and hashtopussy is user accounts. These accounts allow you to set user privileges to specific users.

- **View user** (1): This user can only see their own account information and Tasks this includes task progress and number of cracks. They cannot see plain text password cracks or any other information.
- **Read only user** (5): Has the same permissions as lower users (1) plus they can see Hashlists, Superhashlists, Tasks, Chunk Activity and Llain text password cracks
- **Normal User** (20): Has the same permissions as lower users (1,5) plus access to Agent Data, Files, Hashcat Releases. User can Create Tasks, Preconf Tasks, Supertasks, Hashlists, and Superhashlists. User cannot create Agents, Hashcat Releases, Modify agents they do not own, or Create other users
- **Superuser** (30): Has read/write on everything except creating other users or modifying user accounts
- **Admin** (50): All hail our dark lord and master!
