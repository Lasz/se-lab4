# Tests

## fireTorpedo()

### T1: Torpedo can be fired
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has atleast 1 torpedo
    * First has a failure rate of 0
#### Steps:
1. Fire a single torpedo
#### Result:
Success

### T2.1: Firing is alternating between stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has atleast 1 torpedo
    * First store has a failure rate of 1
    * Second store has atleast 1 torpedo
    * Second store has a failure rate of 0
#### Steps:
1. Fire a single torpedo
2. Fire a single torpedo
#### Result:
Fail, Success

### T2.2: Firing is alternating between stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has atleast 1 torpedo
    * First store has a failure rate of 0
    * Second store has atleast 1 torpedo
    * Second store has a failure rate of 1
#### Steps:
1. Fire a single torpedo
2. Fire a single torpedo
#### Result:
Success, Fail

### T2.3: Firing is alternating between stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has 0 torpedo
    * Second store has atleast 2 torpedo
    * Second store has a failure rate of 0
#### Steps:
1. Fire a single torpedo
2. Fire a single torpedo
#### Result:
Success, Success

### T2.4: Firing is alternating between stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has atleast 2 torpedo
    * First store has a failure rate of 0
    * Second store has 0 torpedo
#### Steps:
1. Fire a single torpedo
2. Fire a single torpedo
#### Result:
Success, Success

### T2.5: Firing is alternating between stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has at 1 torpedo
    * First store has a failure rate of 0
    * Second store has atleast 2 torpedo
    * Second store has a failure rate of 0
#### Steps:
1. Fire a single torpedo
2. Fire a single torpedo
2. Fire a single torpedo
#### Result:
Success, Success, Success

### T3: Firing fails on empty stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has 0 torpedo
    * Second store has 0 torpedo
#### Steps:
1. Fire a single torpedo
2. Fire a single torpedo
#### Result:
Fail, Fail

### T4: Fire from all stores
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * Both stores has atleast 1 torpedo
    * Both stores has a failure rate of 0
#### Steps:
1. Fire all torpedo
#### Result:
Success

### T5.1: Firing from all stores succeeds if any one is empty
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has atleast 1 torpedo
    * First store has a failure rate of 0
    * Second store has 0 torpedo
#### Steps:
1. Fire all torpedo
#### Result:
Success

### T5.2: Firing from all stores succeeds if any one is empty
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has 0 torpedo
    * Second store has atleast 1 torpedo
    * Second store has a failure rate of 0
#### Steps:
1. Fire all torpedo
#### Result:
Success

### T6: Firing from all stores fails if both are empty
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has 0 torpedo
    * Second store has 0 torpedo
#### Steps:
1. Fire all torpedo
#### Result:
Fail

### T7.1: Firing fails if store is empty after last firing
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has 1 torpedo
    * First store has a failure rate of 0
    * Second store has 0 torpedo
#### Steps:
1. Fire torpedo torpedo
2. Fire torpedo torpedo
#### Result:
Success, Fail

### T7.2: Firing fails if store is empty after last firing
#### Pre-conditions:
* GT4500 Spaceship is initialized:
    * First store has 0 torpedo
    * Second store has 1 torpedo
    * Second store has a failure rate of 0
#### Steps:
1. Fire torpedo torpedo
2. Fire torpedo torpedo
#### Result:
Success, Fail
