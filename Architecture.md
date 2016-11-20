This is the planned architecture of the prototype.

# Server

A simple java server that can receive http requests.  It holds in memory the undistributed messages, and then pops them off the queue when requested.

The server contains and persists to disk multiple activities, groups, and roles:

* An activity is a predefined set of snap files attached to roles
* A group is a running activity
* A role is a member of an activity that's associated with a snap file

Two kinds of messages can be sent via the server:

* Simple key/value pair messages
* Sprites

Error checking that is not done includes, but should probably be fixed after the prototype:

* Ensuring messages receive destinations
* Strategy for handling memory problems due to too many messages in queue
* Handling latency issues

Features that may be of interest after prototype:

* Multiple message sending/receiving
* Broadcast messages, or messages that can go to a number of receivers
* Ability to ensure that the message sender is not the receiver, if desired
* Admin interface for non technical users
* Server running from within a browser (chrome app or similar)

# Client

A library to enable SNAP programs to send and receive messages.  When loaded, a daemon sprite that manages the connections is built.  That sprite provides functions that take sprites as arguments, sending them to the server and destroying them locally.  It also has a polling mechanism that will create sprites in the local world.  This mechanism includes a potential description of what sprites are acceptable to this world.

The library also supports sending and receiving simple key/value pair messages, and filtering on them.

Error checking that is not included:

* Ensuring the sprites get to the server
* Ensuring the current world does not get overrun
* Handling malformed sprites and bad data

Features for post prototype work:

* Sending monitoring information to the server about its current state
* Enhanced UI for state of the network
* Arbitrary displayable data enhanced UI that comes from the server
