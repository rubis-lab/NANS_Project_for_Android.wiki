# ActivityManager

public class ActivityManager <br />
 extends Object

java.lang.Object <br />
 ↳ android.app.ActivityManager

---
## Summary

### Constants

| Type | Name                                                                  |
| ---- | --------------------------------------------------------------------- |
| int  | [SET_EXTERNAL_DISPLAY_AND_STAY]                                       |
| int  | [SET_EXTERNAL_DISPLAY_AND_GO_HOME](#set_external_display_and_go_home) |

### Public methods

| Return Type | Prototype                                                                                    |
| -------     | -------------------------------------------------------------------------------------------- |
| boolean     | [setExternalDisplay](#setexternaldisplay)(String packageName, [Display] display)             | 
| boolean     | [setExternalDisplay](#setexternaldisplay-1)(int taskId, [Display] display)                   | 
| boolean     | [setExternalDisplay](#setexternaldisplay-2)(String packageName, [Display] display, int flag) |
| boolean     | [setExternalDisplay](#setexternaldisplay-3)(int taskId, [Display] display, int flag)         |

---
## Constants

### SET_EXTERNAL_DISPLAY_AND_STAY
###### int SET_EXTERNAL_DISPLAY_AND_STAY

### SET_EXTERNAL_DISPLAY_AND_GO_HOME
###### int SET_EXTERNAL_DISPLAY_AND_GO_HOME


---
## Public methods

### setExternalDisplay
###### boolean setExternalDisplay(String packageName, [Display] display)
##### Equivalent to calling [setExternalDisplay(String, Display, int)](#setexternaldisplay-2) with [SET_EXTERNAL_DISPLAY_AND_STAY] flag.

### setExternalDisplay
###### boolean setExternalDisplay(int taskId, [Display] display)
##### Equivalent to calling [setExternalDisplay(int, Display, int)](#setexternaldisplay-3) with [SET_EXTERNAL_DISPLAY_AND_STAY] flag.

### setExternalDisplay
###### boolean setExternalDisplay(String packageName, [Display] display, int flag)

### setExternalDisplay
###### boolean setExternalDisplay(int taskId, [Display] display, int flag)



---

[Display]: https://developer.android.com/reference/android/view/Display.html
[SET_EXTERNAL_DISPLAY_AND_STAY]: #set_external_display_and_stay
