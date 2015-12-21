##FanConfiguration
Defines how NBFC controls a fan.

A NBFC config file consists of 3 parts:
- [[Basic fan configuration]]
- Two or more [[Temperature threshold]] elements
- Zero or more [[Fan speed percentage override]] elements

Structure of a fan configuration element:
```xml
<FanConfiguration>
    <!-- 
        Basic fan configuration
    -->
    <TemperatureThresholds>
        <!-- 
            Two or more <TemperatureThreshold/> elements
        -->
    </TemperatureThresholds>
    <FanSpeedPercentageOverrides>
        <!-- 
            Zero or more <FanSpeedPercentageOverride/> elements
        -->
    </FanSpeedPercentageOverrides>
</FanConfiguration>
```