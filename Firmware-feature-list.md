### This is a draft for implementation, not yet implemented!

The host software can ask lw.comm-server for a list of firmware supported features by sending getFeatureList().
If a machine with a supported firmware is connected, an object with the feature-list will be returned (else null).

These are the available features:

    pause - true|false
    resume - true|false
    stop - true|false
    reset - true|false
    home - true|false
    disableMotors - true|false
    feedOverride - true|false
    spindleOverride - true|false
    dynamicPWM-M4 - true|false
    xAxes - true|false
    yAxes - true|false
    zAxes - true|false
    aAxes - true|false
