# v0.1
## Character Stat Management
## Worker Stat Management
## Multi Character Stat Management

# v0.2
## Worker resource management
### Objective
1. Reduce the use of resource token for gather & scavenge action.
2. User able to manually record the resources from player's detail page.

### User Flow
#### Happy Flow
1. Create new player
2. Go to `Player Detail` > `Worker`
3. Upon clicking `Worker`row, it will expand to show list of resource icon.
4. Upon clicking resource icon, it will add to that specific worker resource pool (up to 6 resources).

#### Mockup
- Worker Resource Flow: https://www.figma.com/file/ws9WLCVgyoKp0AQmdMpRDq/Worker-Resource-Flow?node-id=0%3A1
- Old Barn Flow: `TBD`


### Technical Flow
#### Services
- Worker Service: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#worker-service
- Resource Service: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#resource-service

#### DB Changes
- Worker Collection: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#worker-collection
- Worker Seed: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#worker-collection-1
- Resource Collection: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#resource-collection
- Resource Seed: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#resource-collection-1
- Player Collection Changes: https://github.com/Nadzmi-Mini-Project/cok-companion/wiki/Technical-Documentation#player-collection


## Old barn resource management
### Objective
1. Reduce the use of resource token for gather & scavenge action.
2. Player can just click on an action to automatically dump all resources into a global pool called Old Barn.

### User Flow

### Technical Flow

## Other enhancement or bug fixes
1. Refactor the usage of stat config.

# v0.3