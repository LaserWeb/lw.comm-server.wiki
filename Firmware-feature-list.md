The host software can ask lw.comm-server for a list of firmware supported features by sending getFeatureList().
If a machine with a supported firmware is connected, an object with the feature-list will be returned (else null).

These are the available features:
* canDisableMotors
* canFeedOverride
* canSpindleOverride
* hasXAxes
* hasYAxes
* hasZAxes
* hasAAxes
