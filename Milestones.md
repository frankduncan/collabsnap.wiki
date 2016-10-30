# Milestones
Each milestone is made up of the commit messages leading up to it.  Any commit that doesn't match a milestone item should either not exist, be bundled with one that does, or necessitate a change in the milestone list.

## 0.3 Activities on server part 1
* [x] In-memory database of activities with simple object dump persistence - [cc9f551](http://github.com/frankduncan/collabsnap/commit/cc9f551)
* [ ] Admin page for update of activies
* [ ] Add roles to activities, with correlating snap files, stored on server
* [ ] Landing page with dropdowns for activities, group (dropdown or new group), and roles that redirects
* [ ] /\<activityname\>/\<group\>?role=\<role\> page loads up correct snap file

## 0.4 Activites on server part 2
* [ ] collabsnap library aware of activity, group and role
* [ ] collabsnap library aware of a unique id for this instance
* [ ] group messages create group on server if none exist
* [ ] server sends messages only within activity/group
* [ ] groups die after 24 hours of inactivity
* [ ] lightdark on server

## 0.5 Leader/Follower models
* [ ] tiled lightdark on server - geographic multimodel first pass (no recovery from drops)
* [ ] tiled lightdark - recovery from participants coming and going
* [ ] tiled lightdark - recovery of leader
* [ ] server tracks variables with id/activity/group/role
* [ ] tiled lightdark - leader watches variables tracked on server

## 0.6 - Example of simple distributed topographical SNAP
## 0.7 - Client/Server architecture via models
## 0.8 - Example of client/server architecture
## 0.9 - Error handling and logging
## 1.0 - Prototype complete
## 1.1 - Browser only server

# Changelog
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
