# Diagram showing EventStream "Ecosystem"

To see a bigger version of the photo, right-click on it and click "View Image"

![EventStream "Ecosystem"](https://cloud.githubusercontent.com/assets/8413037/11292293/bb84d8d4-8f00-11e5-930a-f1f8bdcf9f88.jpg)

# Various ways to create an EventStream...
### ...Using the factory methods from `EventStreams`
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
  - never() - not shown in diagram

### ...using EventSource
  - new EventSource()

### ...using Val/Var
  - valuesOf()
  - changesOf()
  - invalidationsOf()