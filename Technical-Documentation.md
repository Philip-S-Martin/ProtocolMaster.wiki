## Schedule Programming API

Within the built application files, ProtocolMasterCore.dll is available and is a schedule programming API. Documentation can be created on request (philip@philipm.net). The API is extensive enough to generate, store, and execute schedules entirely without the ProtocolMaster.exe application.

- [API source code](https://github.com/Philip-S-Martin/ProtocolMaster/tree/master/ProtocolMasterCore)

## Interpreter Extensions
Extensions can be developed to generate schedules that can be consumed by the Protocol Master application. McIntyreAFC is an example created for our pilot lab that consumes excel files and produces a complex and highly configurable schedule of events. The extensions folder can be located using the file menu.

- [McIntyreAFC source code](https://github.com/Philip-S-Martin/ProtocolMaster/tree/master/McIntyreAFC)

## Driver Extensions

Driver extensions take a list of events and execute them on hardware. Schedulino is an example that can drive Arduinos loaded with some custom firmware. The extensions folder can be located using the file menu.

- [Schedulino Driver source code](https://github.com/Philip-S-Martin/ProtocolMaster/blob/master/McIntyreAFC/SchedulinoDriver.cs)
- [Schedulino Arduino source code](https://github.com/Philip-S-Martin/ProtocolMaster/tree/master/Arduino/Schedulino)