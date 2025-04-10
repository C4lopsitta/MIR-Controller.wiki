## BatteryStatus.kt

This object is an enumeration which later defines the Image to use for the battery.

```
enum class BatteryStatus {  
    FULL_7,  
    ALMOST_FULL_6,  
    ALMOST_MID_FULL_5,  
    MID_4,  
    ALMOST_LOW_3,  
    LOW_2,  
    ALMOST_EMPTY_1,  
    EMPTY_0;
}
```

### Method
#### toIcon(): ImageVector

This method returns the correct image depending on the current value.

### Companion Object

The class [[BatteryStatus|BatteryStatus]] comes with a companion object which with the method fromBatteryPercentage(percentage: Float): BatteryStatus given the battery percentage returns the correct [[BatteryStatus|BatteryStatus]] value.