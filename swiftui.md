


## VALUE TYPES (string, double, etc)

    @State              The view owns the data (usually a simple value type like string or double)

    @Binding            The simple value data (string, float) is passed to the view on construction and creates a two way binding to it

    @Published          Model classes define these to publish changes to value types

## OBJECT TYPES

    @StateObject        The view owns the model data but this is a full class that implements `ObservableObject`  
    
    @ObservedObject     The model data is passed to the view on construction. Must implement `ObservableObject` 
                        (our normal case! The same as @Binding with class types) 

    @EnvironmentObject  Same as @Binding (passed in model data implementing ObservableObject), 
                         but comes from a global environment system instead 



## Model Example

    class Model: ObservableObject {
       @State var state: String
       @Binding var binded: String
       @Published var published: String
       init() {
           // State
           let getState = state                              // String (same as $state.wrappedValue)
           let dollarState = $state                          // Binding<String>
           let underscoreState = _state                      // State<String>
           let dollarStateWrapped = $state.wrappedValue      // String
           let dollarStateProjected = $state.projectedValue  // Binding<String>

           // Binded
           let dollarBinded = $binded                        // Binding<String>
           let underscoreBinded = _binded                    // Binding<String>
           let getBinded = binded                            // String (same as $binded.wrappedValue)
           let dollarBindedWrapped = $binded.wrappedValue    // String
           
           // Published
           let dollarPublished = $published                  // Published<String>.Publisher
           let underscorePublished = _published              // Published<String>
           let getPublished = published                      // String
       }
    }
      

    

## @Binding Example
                   