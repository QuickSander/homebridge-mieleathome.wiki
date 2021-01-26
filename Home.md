# State mapping


Miele State         | HomeKit InUse | HomeKit Active | Displayed in Home
--------------------|----------------|----------------|-------------------
Off = 1             | 0              | 0              | Off
ProgramSelected = 3 | 0              | 1              | Starting
WaitingToStart = 4  | 0              | 1              | Starting
InUse = 5           | 1              | 1              | Running
Finished = 7        | 0              | 1              | Starting
Cancelled = 9       | 0              | 1              | Starting 