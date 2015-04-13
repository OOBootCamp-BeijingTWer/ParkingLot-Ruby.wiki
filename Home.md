## Tast for parking boy:
1.  **Given** a parking boy and two parking lots
 **When** ask parking boy to store one car and pick the car
 **Then** could get the car back 

1.   **Given** a parking boy and two parking lots
 **When** ask parking boy to store one car and pick the car by myself
 **Then** could get the car back

1. **Given** a parking boy and two parking lots 
	**When** store by myself and ask parking boy to pick the car 
	**Then** could get the car one

1. **Given** a parking boy and two empty parking lots
	**When**  store a car
	**Then**  should get car from first parking lot

1. **Given** a parking boy and parking lot A full and parking lot B not full
	**When**  store a car
	**Then** should get the car from parking lot B

1. **Given** a parking boy and two parking lots are all full 
	**When**  store a car 
	**Then** should not success

1. **Given** a parking boy and two parking lots are all empty 
	**When**  get a car 
	**Then** should not success

1. **Given** a parking boy and two parking lots and one stored car 
	**When**  pick the car twice 
	**Then** should not success

1. **Given** a parking boy and two parking lots and one stored car 
	**When**  pick the car twice 
	**Then** should not success


## Tast for smart parking boy:
###### smart parking boy can store the car into the parking lot which has most space

* Think about smart boy should do as parking boy when different parking lots have same space

1.  **Given** smart boy and two parking lots which A has one space and B has two space 
**When** store a car by smart boy
**Then** could get the car from parking lot B which has more space