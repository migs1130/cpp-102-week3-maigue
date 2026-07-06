flowchart TD
    A[Fare] --> B(Distance)
    B --> C{Location1 - Location2}
    B --> D[Distance of location1 and location2]
    C --> E[Sum of the length and width]
    C --> D 
    D --> E[The total fixed paid fare subtracted to each location]
    