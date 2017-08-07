# ActivityManager

public class ActivityManager <br />
extends Object <br />

java.lang.Object <br />
↳android.app.ActivityManager <br />

---
## Summary

### Constants

| Type | Name                                                                  |
| ---- | --------------------------------------------------------------------- |
| int  | [SET_EXTERNAL_DISPLAY_AND_STAY](#set_external_display_and_stay)       |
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
int SET_EXTERNAL_DISPLAY_AND_STAY

### SET_EXTERNAL_DISPLAY_AND_GO_HOME
int SET_EXTERNAL_DISPLAY_AND_GO_HOME


---
## Public methods

### setExternalDisplay
boolean setExternalDisplay(String packageName, Display display)

### setExternalDisplay
boolean setExternalDisplay(int taskId, Display display)

### setExternalDisplay
boolean setExternalDisplay(String packageName, Display display, int flag)

### setExternalDisplay
boolean setExternalDisplay(int taskId, Display display, int flag)



---

[Display]: https://developer.android.com/reference/android/view/Display.html
