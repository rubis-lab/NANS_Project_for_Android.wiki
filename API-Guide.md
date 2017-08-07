# ActivityManager

public class ActivityManager <br />
 extends Object

java.lang.Object <br />
 ↳ android.app.ActivityManager

#### This is the extension of the original [ActivityManager](https://developer.android.com/reference/android/app/ActivityManager.html) to provide NANS featuring method.

---
## Summary

### Constants

| Type | Name                               |
| ---- | ---------------------------------- |
| int  | [SET_EXTERNAL_DISPLAY_AND_STAY]    |
| int  | [SET_EXTERNAL_DISPLAY_AND_GO_HOME] |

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
#### Set the external display, then stay here.
#### Constant Value: 0 (0x00000000)

<br />

### SET_EXTERNAL_DISPLAY_AND_GO_HOME
###### int SET_EXTERNAL_DISPLAY_AND_GO_HOME
#### Set the external display, then start the launcher activity.
#### Constant Value: 1 (0x00000001)




---
## Public methods

### setExternalDisplay
###### boolean setExternalDisplay (String packageName, [Display] display)
#### Equivalent to calling [setExternalDisplay(String, Display, int)](#setexternaldisplay-2) with the [SET_EXTERNAL_DISPLAY_AND_STAY] flag.
#### Parameters
| Name        | Description                                                       |
| ----------- | ----------------------------------------------------------------- |
| packageName | **String** The name of the package that is to be moved.           |
| display     | **[Display]** The Display object where the package will be moved. |

<br />

### setExternalDisplay
###### boolean setExternalDisplay (int taskId, [Display] display)
#### Equivalent to calling [setExternalDisplay(int, Display, int)](#setexternaldisplay-3) with the [SET_EXTERNAL_DISPLAY_AND_STAY] flag.
#### Parameters
| Name    | Description                                                       |
| ------- | ----------------------------------------------------------------- |
| taskId  | **int** The identifier of the task to be moved.                   |
| display | **[Display]** The Display object where the package will be moved. |


<br />

### setExternalDisplay
###### boolean setExternalDisplay (String packageName, [Display] display, int flag)
#### Ask that the package associated with a given pacakge name be moved to the display with the flag.
#### Parameters
| Name        | Description                                                       |
| ----------- | ----------------------------------------------------------------- |
| packageName | **String** The name of the package that is to be moved.           |
| display     | **[Display]** The Display object where the package will be moved. |
| flag        | **int** Additional operational flag.<br /> Value is either [SET_EXTERNAL_DISPLAY_AND_STAY] or [SET_EXTERNAL_DISPLAY_AND_GO_HOME]. |

<br />

### setExternalDisplay
###### boolean setExternalDisplay (int taskId, [Display] display, int flag)
#### Ask that the task associated with a given task ID be moved to the display with the flag.
#### Parameters
| Name    | Description                                                       |
| ------- | ----------------------------------------------------------------- |
| taskId  | **int** The identifier of the task to be moved.                   |
| display | **[Display]** The Display object where the package will be moved. |
| flag    | **int** Additional operational flag.<br /> Value is either [SET_EXTERNAL_DISPLAY_AND_STAY] or [SET_EXTERNAL_DISPLAY_AND_GO_HOME]. |



---

[Display]: https://developer.android.com/reference/android/view/Display.html
[SET_EXTERNAL_DISPLAY_AND_STAY]: #set_external_display_and_stay
[SET_EXTERNAL_DISPLAY_AND_GO_HOME]: #set_external_display_and_go_home