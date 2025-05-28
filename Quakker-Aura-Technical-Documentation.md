## Modules

<dl>
<dt><a href="#module_quakkerContainerController">quakkerContainerController</a></dt>
<dd><p>This module defines the controller for the QuakkerContainer Lightning component.</p>
</dd>
<dt><a href="#module_quakkerContainerHelper">quakkerContainerHelper</a></dt>
<dd><p>This module defines the helper for the QuakkerContainer Lightning component.</p>
</dd>
</dl>

<a name="module_quakkerContainerController"></a>

## quakkerContainerController
This module defines the controller for the QuakkerContainer Lightning component.


* [quakkerContainerController](#module_quakkerContainerController)
    * [~doInit(component, event, helper)](#module_quakkerContainerController..doInit)
    * [~handleStatusChange(component, event, helper)](#module_quakkerContainerController..handleStatusChange)
    * [~handleQuakkerStatusChange(component, event, helper)](#module_quakkerContainerController..handleQuakkerStatusChange)
    * [~handleOmniLogin(component, event, helper)](#module_quakkerContainerController..handleOmniLogin)
    * [~handleOmniLogout(component, event, helper)](#module_quakkerContainerController..handleOmniLogout)
    * [~handleStatusSelect(component, event, helper)](#module_quakkerContainerController..handleStatusSelect)
    * [~handleShowQuakkerUtilityEvent(component, event, helper)](#module_quakkerContainerController..handleShowQuakkerUtilityEvent)
    * [~handleMinimize(component, event, helper)](#module_quakkerContainerController..handleMinimize)
    * [~handleChanged()](#module_quakkerContainerController..handleChanged)

<a name="module_quakkerContainerController..doInit"></a>

### quakkerContainerController~doInit(component, event, helper)
Initializes the component by loading setup configuration

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The initialization event |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleStatusChange"></a>

### quakkerContainerController~handleStatusChange(component, event, helper)
Handles status changes from OmniChannel and updates the phone app

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The status change event containing statusName parameter |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleQuakkerStatusChange"></a>

### quakkerContainerController~handleQuakkerStatusChange(component, event, helper)
Handles status changes from Quakker and synchronizes with OmniChannel if enabled

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The status change event containing statusName parameter |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleOmniLogin"></a>

### quakkerContainerController~handleOmniLogin(component, event, helper)
Handles OmniChannel login events

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The login event containing statusId parameter |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleOmniLogout"></a>

### quakkerContainerController~handleOmniLogout(component, event, helper)
Handles OmniChannel logout events and sets status to offline

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The logout event |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleStatusSelect"></a>

### quakkerContainerController~handleStatusSelect(component, event, helper)
Handles manual status selection and updates OmniChannel status

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The status selection event |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleShowQuakkerUtilityEvent"></a>

### quakkerContainerController~handleShowQuakkerUtilityEvent(component, event, helper)
Handles events to show/maximize the Quakker utility window

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The show utility event |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleMinimize"></a>

### quakkerContainerController~handleMinimize(component, event, helper)
Minimizes the utility window

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| event | <code>Object</code> | The minimize event |
| helper | <code>Object</code> | The component helper |

<a name="module_quakkerContainerController..handleChanged"></a>

### quakkerContainerController~handleChanged()
Handles component changes and refreshes the view

**Kind**: inner method of [<code>quakkerContainerController</code>](#module_quakkerContainerController)  
<a name="module_quakkerContainerHelper"></a>

## quakkerContainerHelper
This module defines the helper for the QuakkerContainer Lightning component.


* [quakkerContainerHelper](#module_quakkerContainerHelper)
    * [~getSetup(component)](#module_quakkerContainerHelper..getSetup) -- <code>Promise</code>
    * [~initializeAfterSetup(component)](#module_quakkerContainerHelper..initializeAfterSetup)
    * [~initOmniChannel(component)](#module_quakkerContainerHelper..initOmniChannel)
    * [~checkOmniChannelAvailability(component)](#module_quakkerContainerHelper..checkOmniChannelAvailability) -- <code>Promise.&lt;boolean&gt;</code>
    * [~changeOmniStatus(component, statusName)](#module_quakkerContainerHelper..changeOmniStatus)
    * [~fetchPresenceStatuses(component)](#module_quakkerContainerHelper..fetchPresenceStatuses) -- <code>Promise</code>
    * [~handleUpdateUtilityLabel(component, newLabel)](#module_quakkerContainerHelper..handleUpdateUtilityLabel)
    * [~universalErrorHandler(component, errors)](#module_quakkerContainerHelper..universalErrorHandler)
    * [~handleShowToastMessage(component, title, message, type, mode)](#module_quakkerContainerHelper..handleShowToastMessage)

<a name="module_quakkerContainerHelper..getSetup"></a>

### quakkerContainerHelper~getSetup(component) -- <code>Promise</code>
Retrieves setup configuration from the server

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  
**Returns**: <code>Promise</code> - Promise that resolves with setup data or rejects with error  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |

<a name="module_quakkerContainerHelper..initializeAfterSetup"></a>

### quakkerContainerHelper~initializeAfterSetup(component)
Initializes component features after setup is loaded

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |

<a name="module_quakkerContainerHelper..initOmniChannel"></a>

### quakkerContainerHelper~initOmniChannel(component)
Initializes OmniChannel connection with retry logic

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |

<a name="module_quakkerContainerHelper..checkOmniChannelAvailability"></a>

### quakkerContainerHelper~checkOmniChannelAvailability(component) -- <code>Promise.&lt;boolean&gt;</code>
Checks if OmniChannel is available and sets component status accordingly

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - Promise that resolves with availability status  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |

<a name="module_quakkerContainerHelper..changeOmniStatus"></a>

### quakkerContainerHelper~changeOmniStatus(component, statusName)
Changes the OmniChannel presence status

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| statusName | <code>string</code> | The name of the status to change to |

<a name="module_quakkerContainerHelper..fetchPresenceStatuses"></a>

### quakkerContainerHelper~fetchPresenceStatuses(component) -- <code>Promise</code>
Fetches available presence statuses from the server

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  
**Returns**: <code>Promise</code> - Promise that resolves when statuses are loaded or rejects with error  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |

<a name="module_quakkerContainerHelper..handleUpdateUtilityLabel"></a>

### quakkerContainerHelper~handleUpdateUtilityLabel(component, newLabel)
Updates the utility bar label

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| newLabel | <code>string</code> | The new label text to display |

<a name="module_quakkerContainerHelper..universalErrorHandler"></a>

### quakkerContainerHelper~universalErrorHandler(component, errors)
Universal error handler that displays toast messages and logs errors

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| errors | <code>Array</code> \| <code>Object</code> | Array of error objects or single error object |

<a name="module_quakkerContainerHelper..handleShowToastMessage"></a>

### quakkerContainerHelper~handleShowToastMessage(component, title, message, type, mode)
Displays a toast message to the user

**Kind**: inner method of [<code>quakkerContainerHelper</code>](#module_quakkerContainerHelper)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>Object</code> | The Lightning component |
| title | <code>string</code> | The toast title |
| message | <code>string</code> | The toast message |
| type | <code>string</code> | The toast type (info, success, warning, error) |
| mode | <code>string</code> | The toast mode (dismissible, pester, sticky) |

