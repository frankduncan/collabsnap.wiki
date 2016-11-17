# Milestones
Each milestone is made up of the commit messages leading up to it.  Any commit that doesn't match a milestone item should either not exist, be bundled with one that does, or necessitate a change in the milestone list.

## 0.5 Leader/Follower models Part 1
* [x] tiled lightdark on server - server with tiles with three states - [490a03c](http://github.com/frankduncan/collabsnap/commit/490a03c)
* [x] server message passing - simple string messages, key and value - [9a219dd](http://github.com/frankduncan/collabsnap/commit/9a219dd)
* [x] server message passing - polling can filter on message key - [3748b30](http://github.com/frankduncan/collabsnap/commit/3748b30)
* [x] tiled lightdark on server - server assigns participant to tile - [ab5736c](http://github.com/frankduncan/collabsnap/commit/ab5736c)
* [x] tiled lightdark on server - informs tile participant of color - [e8eef92](http://github.com/frankduncan/collabsnap/commit/e8eef92)
* [ ] tiled lightdark on server - wander clone coordinates mutated by server
* [ ] tiled lightdark on server - wander clone sent to tile currently over
* [ ] tiled lightdark on server - wander clone not sent if tile currently over is unassigned to a participant
* [ ] tiled lightdark on server - wander clone wanders on clients
* [ ] tiled lightdark on server - wander clone gains energy on light, losing if on dark
* [ ] tiled lightdark on server - wander clone goes back to server when touching boundary (use message to pass back coordinate information)
* [ ] tiled lightdark on server - wander moves one step, bounces if applicable, then makes new determination about what to do
* [ ] tiled lightdark on server - wander source on server moves if tile is unassigned
* [ ] tiled lightdark on server - wander clone sent to next tile with coordinates mutated
* [ ] tiled lightdark on server - geographic multimodel first pass (no recovery from drops)

## 0.6 Leader/Follower models Part 2
* [ ] tiled lightdark - recovery from participants coming and going
* [ ] tiled lightdark - recovery of leader
* [ ] server tracks variables with id/activity/group/role
* [ ] tiled lightdark - leader watches variables tracked on server

## 0.7 - Client/Server architecture via models
## 0.8 - Example of client/server architecture
## 0.9 - Error handling and logging
## 1.0 - Prototype complete
## 1.1 - Browser only server

# Changelog

## [0.4 Activites on server part 2](https://github.com/frankduncan/collabsnap/releases/tag/0.3)
* [x] Split message queue out of servlet into groups - [eb72ad6](http://github.com/frankduncan/collabsnap/commit/eb72ad6)
* [x] collabsnap library aware of activity and group - [11455c1 ](http://github.com/frankduncan/collabsnap/commit/11455c1)
* [x] collabsnap library aware of a unique id for this instance - [f90fbc7 ](http://github.com/frankduncan/collabsnap/commit/f90fbc7)
* [x] groups die after 24 hours of inactivity - [ac2869d](http://github.com/frankduncan/collabsnap/commit/ac2869d)
* [x] allow empty snap file for roles - [0952cd3](http://github.com/frankduncan/collabsnap/commit/0952cd3)
* [x] replace snap files in activities - [3a082e8](http://github.com/frankduncan/collabsnap/commit/3a082e8)

## [0.3 Activities on server part 1](https://github.com/frankduncan/collabsnap/releases/tag/0.3)
* [x] In-memory database of activities with simple object dump persistence - [cc9f551](http://github.com/frankduncan/collabsnap/commit/cc9f551)
* [x] Admin page for update of activies - [93e0dba](http://github.com/frankduncan/collabsnap/commit/93e0dba)
* [x] Add roles to activities, with correlating snap files, stored on server - [5c96672](http://github.com/frankduncan/collabsnap/commit/5c96672)
* [x] Landing page with dropdowns for activities, group (dropdown or new group), and roles that redirects - [b7f9804](http://github.com/frankduncan/collabsnap/commit/b7f9804)
* [x] /\<activityname\>/\<group\>?role=\<role\> page loads up correct snap file - [160b5d8](http://github.com/frankduncan/collabsnap/commit/160b5d8)

## [0.2 - Two breed collaborative model](https://github.com/frankduncan/collabsnap/releases/tag/0.2)
* [x] Add collabsnap-send-myself-to-server - [d654c12](http://github.com/frankduncan/collabsnap/commit/d654c12)
* [x] Add sprite as clone or sprite - [76bccce](http://github.com/frankduncan/collabsnap/commit/76bccce)
* [x] Conditional receiving based on an attribute - [a3ced1a](http://github.com/frankduncan/collabsnap/commit/a3ced1a)
* [x] Create lightdark example for clone sending - [5066235](http://github.com/frankduncan/collabsnap/commit/5066235)
* [x] First pass collaborative model - [c8d35ca](http://github.com/frankduncan/collabsnap/commit/c8d35ca)

## [0.1 - A sprite gets sent and received](https://github.com/frankduncan/collabsnap/releases/tag/0.1)
* [x] Sprite serialization - [0b8d16a](http://github.com/frankduncan/collabsnap/commit/0b8d16a)
* [x] Serialized sprite gets sent to server - [560e455](http://github.com/frankduncan/collabsnap/commit/560e455)
* [x] Serialized sprite gets sent to client - [3a6af1f](http://github.com/frankduncan/collabsnap/commit/3a6af1f)
* [x] Sprite deserialization - [73ea4f4](http://github.com/frankduncan/collabsnap/commit/73ea4f4)
* [x] Sprite gets "flag pressed" call after deserialization - [264ee48](http://github.com/frankduncan/collabsnap/commit/264ee48)
* [x] Distributable war created for release - [7eddafe](http://github.com/frankduncan/collabsnap/commit/7eddafe)

## [0.0 - Initial release](https://github.com/frankduncan/collabsnap/releases/tag/0.0)
* [x] Initialize project - [a90f0de](http://github.com/frankduncan/collabsnap/commit/a90f0de)
* [x] Simple java http server - [58280a8](http://github.com/frankduncan/collabsnap/commit/58280a8)
* [x] Snap served from jetty server - [c11fb28](http://github.com/frankduncan/collabsnap/commit/c11fb28)
* [x] Snap initial test block with instructions - [10591ed](http://github.com/frankduncan/collabsnap/commit/10591ed)
* [x] Message sent to server via snap block - [e75deac](http://github.com/frankduncan/collabsnap/commit/e75deac)
* [x] Polling snap program - [c69be24](http://github.com/frankduncan/collabsnap/commit/c69be24)
* [x] Message received from server to snap, creating sprite - [9f482fc](http://github.com/frankduncan/collabsnap/commit/9f482fc)
