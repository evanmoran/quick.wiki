Basic Types:

    var numberValue = 5;
    var stringValue = "hi";                   
    var regexpValue = /.*/;                    // matches all strings
    var dateValue = new DateTime(2000,0,1);    // January 1st, 2000

Arrays:

    var arrayValue = [1,2,3];
    array.length;                              // => 3
    array[0];                                  // => 1
    arrayValue.shift();                        // => 1
    arrayValue.concat([4,5]);                  // => [2,3,4,5]

Functions:

    function namedFunction(a,b){
      return a+b;
    }
    namedFunction(1,2);                           // => 3

    var assignedFunction = function(){            // Inline function
      return 5;
    };
    assignedFunction()                            // => 5

Literal Objects:

    function sumOfTwoNumbers(a,b){
      return a+b;
    }

Debugging 

    console.log('a');         // Output to console
    alert(value);