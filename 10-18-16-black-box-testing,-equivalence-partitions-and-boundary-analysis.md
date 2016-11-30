> Read "Head First" chapters 7-8.<br>
> Read Ron Patton "Software Testing" chapter 5

### Unit Testing vs. System Testing (Both are required)
* Unit tests test code. Is the code correct and do tests do the things right in class and method level?
* System tests test system. System fulfills all the requirements including user stories, use cases, non-functional requirements etc.

### Acceptance test = customers variant of system tests

System fulfills the requirements and is correct in our environments.
### Tests can be automated 
* Involve by other code, scripts, and simulations of the human user, etc.
* Build process can be automatically. Re-run any developers test after commit --> continuous integration.
* Might also include customers tests --> continuous delivery

### Black box vs. Grey box vs. White box
* White(develpers): look at code for coverage
* Grey(tester perspective): look at the intermediate product that not visible to end users. e.g. Log entities, network I/O.
* Black(user perspective): focus on input and output

### Black Box
* Functionality: The class and method do what they supposed to do.
* Validated users input. Reject inappropriate input and Useful message.
* Valid Outputs. In right format and right content.
* State Transitions. Any way user can jump or ship to state transition.
    * e.g. URL hashing to get to a different state in UI, back button, browser history, cache.
    * Need to check and reject.
* Boundary cases and off-by-one errors. 
    *You should test your system with a value that’s just a little too small or just outside the maximum allowable value. For example, checking month 12 (if your months go from 0–11) or month 13 will let you know if you’ve got things just right, or if someone slipped up and forgot about zero-based arrays.
### Broad concept of Bug
* SW doesn't do sth Req. says it should do
* SW does sth Req. says it shouldn't do
* SW does sth Req. doesn't mentioned.
* SW doesn't do sth Req. doesn't mention but should do.
* SW is difficult to understand, hard to use, slow etc.

------------
## Example calculator
### Bugs in calculator Impl vs. Req.
* press + key nothing happen or wrong answers. (Impl)
* after some period of time or number of uses the calculator stop responding. (Impl)
* calculator display all 0s if the battery is weak. (Impl or Req.)
* calculator does add, subtract, multiply, divide and undocumented square root when two buttons are pressed at the same time.(Impl)
* buttons too small = display not clear or in bright light. (Req)

### Black box tests come from Req. not code
If we don't know what to test or how to test, may have bugs in Req.
Good Req. are like good code are testable.

### How to write tests
* Find all inputs to the system as Req.input.
* Not all inputs come from human users.
* Info required from DB file, network, devices is also inputs.
* Responses from library, system call, external APIs are inputs.
* At least one test case for each Req.
* For an input point there are infinite kinds of inputs
    * Not only one test case
    * Can not try all
    * Choose typically

### "Equivalence Partitions" (alas equivalent classes)
> Equivalence partitioning is the process of methodically reducing the huge (infinite) set of possible test cases into a much smaller, but still equally effective, set.

> An equivalence class or equivalence partition is a set of test cases that tests the same
thing or reveals the same bug.

* Set of values we expect SW to behave the same way.
(Not same results)
    * For calc. might all positive integers to behave similarly, but zero or negative integers are different.
    * The alphabet inputs are invalid partition
* Set of equivalence partitions should include more than one partition and include valid partitions and invalid partitions. But not all invalid inputs should treat as equivalent.

### categories of equivalent classes
* range: below, within, above
* length or size: within limit
* sets: members or non-members

### Container data structure
? Set of contents or max/min number of contents
Consider: in or not in container; empty or full container; same element allowed; in some order
#### Special cases for certain data structure
* Tree: node, interior node, leaf, tree with exactly one node, empty tree, full tree, balance or unbalance
* number: negative, zero, positive, integer, # of decimal points/ range of exponent
* string: printing vs. non-printing, special characters meaningful to applications
* file: exist, readable, writable, executable, permissions, correct format, max/min size
Relationship among multiple inputs must consisitent, check what happen when not(date of birth and age)

Need to check every input point and combinations of dependent input point. Ideally, check output point.

### Boundary Analysis
> Boundary conditions are those situations at the edge of the planned operational limits of the software.

A little bit off:

min min-1 min+1<br>
max max-1 max+1
Also, consider how data should represent in computers.
2^n, 2^n+1, 2^n-1<br>
Default, Empty, Blank, Null, Zero, and None

Consider how devious or clueless input users can be as well. Characters too few or too more. upper case & lower cases.

### Sub-Boundary Conditions
Some boundaries, though, that are internal to the software aren’t necessarily apparent to an end user but still need to be checked by the software tester. These are known as sub-boundary conditions or internal boundary conditions.
> When you create your equivalence partitions, consider whether powers-of-two boundary conditions need to be included in your partition. For example, if your software accepts a range of numbers from 1 to 1000, you know to include in your valid partition 1 and 1000, maybe 2 and 999. To cover any possible powers-of-two sub-boundaries, also include the nibble boundaries of 14, 15, and 16, and the byte boundaries of 254, 255, and 256.

### A lot to test
> Good code often has 3* as many lines as test code as application code.

> Good code also has independent test cases. Can be run in any orders with same results.

Test cases or group test cases need set up & tear down. May not have assumption the outcome based on the previous tests. Clean up after themselves. 