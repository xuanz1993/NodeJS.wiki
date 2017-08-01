## Node's event loop
1. events can be externally generated (http, tcp request), can be internally generated (timers)
2. node does not pause and wait for any of these requests to complete, followed non-blocking & event-driven approach 
## Re-organize our code with call-back function as a parameter 
example snap of code:
```
getStuff(inputParam, function(error, results){
   //if error is undefined
   //doing something with results
});
```