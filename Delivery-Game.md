## Premise

If people are unhappy the player looses. City has growing demands

Delivery strategy simulation game.
Player controls delivery company.

City has different districts that need to me unlocked by the player.
Player has hub that can be upgraded.

There is a city map where you can see and track all deliveries. Player can unlock placeable outposts.
Each delivery unit has a specific delivery type and count.


Delivery stations can be moved on map but have a cooldown for movement.

World is hand created. Units always face the moving direction

**Daily costs:**
- rent per outpost
- unit maintenance costs. 
- Upgraded building maintenance costs.

**Money Per Delivery:**
- delivery type
- delivery weight/size

### Inputs for delivery system
- multi target delivery
- delivery type (mail, package)
- individual target delivery size/weight
- total delivery weight that can be carried
[- total delivery size that can be carried]

### Units
- mailman: mail, 1 mails
  - mailman on bicycle, 3 mails
  - mail truck, 5 mails
  - mail truck, 10 mails
- package truck: packages, 1 packages
  - package truck, 3 packages
  - package truck, 5 packages
  - package truck, 10 packages
- package drone: packages, 1 package (travel diagonally)
  - package drone, 5 packages

### Analytics
Player may view a total analytics view for the whole city and a per district view. Possibly window with dropdown.
individual analytics are:
- current mail demand
- current package demand
- delivery weight distribution

### Hub upgrading
Multiple slots for buildings player can create. Each building built once. Some buildings can be upgraded.

Upgrades may upgrade for specific units. Upgrades impact weight system.

- Employee Center -> mail man

- Warehouse -> package trucks

- Drone Port -> package drone

- Analyst Office -> more insights and analytics only single level
  
## UI

- Customer Satisfaction V

- Money V

- Hub/Map Toggle O

- Active Units (per unit type) V

- Options V

- Time options: Pause/Play, Normal Speed, Fast Speed O

- Clock V

- Weekday + Week V

## Later

### Assign Units to warehouses
### Procedural worlds