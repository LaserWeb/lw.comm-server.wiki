### This is a draft for implementation, not yet implemented!

The host software can ask lw.comm-server for a list of firmware supported features by sending getFeatureList().
If a machine with a supported firmware is connected, an object with the feature-list will be returned (else null).

These are the available features:
* canPause
* canResume
* canStop
* canReset
* canHome
* canDisableMotors
* canFeedOverride
* canSpindleOverride
* canM4dynamicPWM
* hasXAxes
* hasYAxes
* hasZAxes
* hasAAxes
