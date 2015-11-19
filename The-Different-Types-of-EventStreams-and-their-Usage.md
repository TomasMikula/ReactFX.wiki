#Various ways to create an EventStream...
###...Using the factory methods from `EventStreams`
- Time-related:
 - ticks()
 - animationFrames()
 - animationTicks()

- Value-related / List-related:
 - valuesOf()
 - nonNullValuesOf()
 - changesOf()
 - invalidationsOf()
 - sizesOf()

- Other
 - eventsOf()
 - never()

###...using EventSource
 - new EventSource()

###...using Val/Var
 - valuesOf()
 - changesOf()
 - invalidationsOf()

#Diagram showing EventStream "Ecosystem"