Debugging 

    console.log('a', 'b', ...);                // Output arguments to console
    console.error('a', 'b', ...);              // Output error to console 
    alert(value);                              // Output to popup window
    debugger;                                  // Cause the debugger to break on this line

Types:

    var numberValue = 5;
    var stringValue = "hi";                   
    var regexpValue = /.*/;                    // matches all strings
    var dateValue = new DateTime(2000,0,1);    // January 1st, 2000

Arrays:

    var arrayValue = [1,2,3];
    array.length;                              // => 3
    array[0];                                  // => 1
    arrayValue.shift();                        // => 1 (removes first element)
    arrayValue.push(4);                        // => [2,3,4]
    arrayValue.concat([5,6]);                  // => [2,3,4,5,6]

Functions:

    function namedFunction(a,b){
      return a+b;
    }
    namedFunction(1,2);                           // => 3

    var assignedFunction = function(){            // Inline function
      return 5;
    };
    assignedFunction()                            // => 5

Objects:

    var obj = {name:'Evan', 'hair color': 'brown'};  // => {name:'Evan', age: 25} 
    obj.name                                         // => 'Evan'
    obj.age = 30                                     // => 30 (assignment can add keys)
    obj['hair color'] = 'red'                        // => 'red' (assign keys with spaces) 


