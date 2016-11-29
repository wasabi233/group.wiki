> Read "Head First" chapters 7-8.<br>
> Read Ron Patton "Software Testing" chapter 7

## Grey Box
Still do not read code (maybe)

Similar to black box but looks below the surface, invisible to users. Looks at internal I/O within the system and subsystems.

### logs and audit trails
* saved persistently or recoverable.
* Correct format and contents file permission

### data destined for other systems
* database on other server or networks
* check format for all outgoing data
* check data details including responses

### system added info
* check sums
* check time stamp

### scraps left lying around
secure risk and resource leak

* delete what is supposed to be deleted
* uninstall should leave system clean

### special cases for web browser "another system"
http headers, cache expiration, cookies

### penetration testing [wiki](https://en.wikipedia.org/wiki/Penetration_test) 
security team can access everything visible from browsers. Like javascript, html...
<br>knowledge of venerability 

====================
## While Box --leverage inside knowledge about code
"coverage": all statements, branchs, def-use path,

intuition: If you have never excute a given *** in the program, how can you konw it won't go wrong?

Basic approach: 
* Find a coverage tool for your language or platform
* Run all the white and grey box tests
* Find that never tested case and invent new input to test them

[Statement coverage .vs. Branch coverage .vs. Path coverage](http://testersthoughtsuncombed.blogspot.com/2013/02/statement-coverage-vs-branch-coverage.html)
### statement
1. Are all statements covered by tests before? If not, why? go 2.
2. Are the statements reachable? Can be checked by static analysis.
3. If reachable, build new input test cases.

### branches -both legs
* If neither leg has been executed, then save as statement.
* If only one, try another

In both cases, in order to force a path, might need to back trace a series of conditions need to be -> path conditions and then solve the contrains

### def-use path
* defination: 
* use: 

Similary need to trace the path, but may have 'dead' path.

Valuable to consider all errors, handling either using exceptions.

### Others
clean after: relase memory, handlers...
thread-safe code

## Testing tool automatically 
Test tools will run test cases automatically, but will not write test code for you.

Useful for CI(continous Intgretion)

Tset cases should be independent.










