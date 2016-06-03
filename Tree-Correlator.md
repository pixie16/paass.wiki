#Known Places
* Place - abstract base class
* PlaceLazy - abstract, does not store multiple activation / deactivation events
* PlaceDetector - most basic (does not depend on children)
* PlaceThreshold - activates if energy between low and high thresholds
* PlaceThresholdOR - as above but depends on children status (’or’ logic operation)
* PlaceCounter - counts number of activation
* PlaceOR - performs ’or’ logic operation on children status
* PlaceAND - performs ’and’ logic operation on children status
* PlaceSwitchANDX - switch–like behavior

#Adding a Place Type
