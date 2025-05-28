## Modules

<dl>
<dt><a href="#module_AddNewNumber">AddNewNumber</a></dt>
<dd><p>This module defines a Lightning Web Component for adding new phone numbers and associated records.</p>
</dd>
<dt><a href="#module_AddNewTask">AddNewTask</a></dt>
<dd><p>This module defines a Lightning Web Component for adding new tasks in the context of phone interactions.</p>
</dd>
<dt><a href="#module_CallHistory">CallHistory</a></dt>
<dd><p>This module defines a Lightning Web Component for managing and interacting with the call history.</p>
</dd>
<dt><a href="#module_CallingScreen">CallingScreen</a></dt>
<dd><p>This module defines a Lightning Web Component for managing the user interface for both outgoing and incoming calls.</p>
</dd>
<dt><a href="#module_SpinnerUtilities">SpinnerUtilities</a></dt>
<dd><p>This module defines utility functions for showing and hiding a spinner using the Lightning Message Service.</p>
</dd>
<dt><a href="#module_ContactInfo">ContactInfo</a></dt>
<dd><p>This module defines a Lightning Web Component for displaying and managing contact information.</p>
</dd>
<dt><a href="#module_CustomLookup">CustomLookup</a></dt>
<dd><p>This module defines a Lightning Web Component for a custom lookup functionality in Salesforce.</p>
</dd>
<dt><a href="#module_CustomLookupNewRecord">CustomLookupNewRecord</a></dt>
<dd><p>This module defines a Lightning Web Component for creating new records with custom lookup functionality.</p>
</dd>
<dt><a href="#module_DhoneCallScreenExitScreen">DhoneCallScreenExitScreen</a></dt>
<dd><p>This module defines a Lightning Web Component that provides an interface for either staying on or exiting the phone call screen.</p>
</dd>
<dt><a href="#module_DialPadSlider">DialPadSlider</a></dt>
<dd><p>This module defines a Lightning Web Component for a dial pad slider in Salesforce.</p>
</dd>
<dt><a href="#module_featureUtils">featureUtils</a></dt>
<dd><p>This module provides utility functions for managing feature flags in LWC components</p>
</dd>
<dt><a href="#module_FooterMenu">FooterMenu</a></dt>
<dd><p>This module defines a Lightning Web Component for a footer menu in Salesforce.</p>
</dd>
<dt><a href="#module_HomeScreen">HomeScreen</a></dt>
<dd><p>This module defines a Lightning Web Component for the home screen of the phone app.</p>
</dd>
<dt><a href="#module_PhoneApp">PhoneApp</a></dt>
<dd><p>This module defines a Lightning Web Component for the main phone application interface.</p>
</dd>
<dt><a href="#module_PhoneAppSettings">PhoneAppSettings</a></dt>
<dd><p>This module defines a Lightning Web Component for handling phone app settings.</p>
</dd>
<dt><a href="#module_PhoneCallScreen">PhoneCallScreen</a></dt>
<dd><p>This module defines a Lightning Web Component for managing the phone call screen.</p>
</dd>
<dt><a href="#module_PhoneCallScreenExitScreen">PhoneCallScreenExitScreen</a></dt>
<dd><p>This module defines a Lightning Web Component that provides an interface for either staying on or exiting the phone call screen.</p>
</dd>
<dt><a href="#module_PhoneContainer">PhoneContainer</a></dt>
<dd><p>This module defines a Lightning Web Component for handling phone interactions.</p>
</dd>
<dt><a href="#module_quakkerWelcomeScreen">quakkerWelcomeScreen</a></dt>
<dd><p>This module defines a Lightning Web Component (LWC) that serves as a welcome screen for the Quakker application.</p>
</dd>
<dt><a href="#module_SearchBar">SearchBar</a></dt>
<dd><p>This module defines a Lightning Web Component for handling search bar interactions.</p>
</dd>
<dt><a href="#module_SearchContainer">SearchContainer</a></dt>
<dd><p>This module defines a Lightning Web Component for managing search functionality within a container.</p>
</dd>
<dt><a href="#module_SearchResults">SearchResults</a></dt>
<dd><p>This module defines a Lightning Web Component for displaying search results.</p>
</dd>
<dt><a href="#module_SipLibController">SipLibController</a></dt>
<dd><p>This module defines a Lightning Web Component for handling SIP based communication using the JsSIP library.</p>
</dd>
<dt><a href="#module_StatusChanger">StatusChanger</a></dt>
<dd><p>This module defines a Lightning Web Component for changing and displaying the agent&#39;s status.</p>
</dd>
<dt><a href="#module_UserRegister">UserRegister</a></dt>
<dd><p>This module defines a Lightning Web Component for user registration,
             specifically for SIP (Session Initiation Protocol) user registration.</p>
</dd>
<dt><a href="#module_Utils">Utils</a></dt>
<dd><p>This module defines a set of utility functions for Lightning Web Components
             which assist in showing toast messages, animations, invoking methods, and more.</p>
</dd>
</dl>

## Members

<dl>
<dt><a href="#tasksButtonClass">tasksButtonClass</a> -- <code>String</code></dt>
<dd><p>If the tasks section is visible, returns a CSS class indicating an active (green background) state; otherwise, returns a class for an inactive (white background) state.</p>
</dd>
<dt><a href="#campaignsButtonClass">campaignsButtonClass</a> -- <code>String</code></dt>
<dd><p>If the tasks section is not visible, returns a CSS class indicating an active (green background) state; otherwise, returns a class for an inactive (white background) state.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#handleInput">handleInput(event)</a></dt>
<dd><p>Event handler for user input in any of the form fields. Updates the <code>record</code> object with the new value.</p>
</dd>
<dt><a href="#addRecord">addRecord()</a></dt>
<dd><p>Initiates the process to add a record in Salesforce, performs validations, and shows toast messages based on operation results.</p>
</dd>
<dt><a href="#validateInputs">validateInputs()</a> -- <code>boolean</code></dt>
<dd><p>Validates the inputs based on the selected object type to ensure necessary fields are filled before creating a record. If fields are missing, constructs an error message.</p>
</dd>
<dt><a href="#prepareFields">prepareFields()</a> -- <code>Object</code></dt>
<dd><p>Prepares a fields object for creating a record based on the selected object type and current input values.</p>
</dd>
<dt><a href="#handleSendRecordEvent">handleSendRecordEvent(record)</a></dt>
<dd><p>Constructs a record object from the created Salesforce record and dispatches a &#39;recordcreated&#39; event to notify parent components or listeners.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Dispatches a &#39;close&#39; event to notify parent components or listeners and clears input fields.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Starts the animation on the given element.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop animation for the given event target.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#disableAddButton">disableAddButton()</a> -- <code>boolean</code></dt>
<dd><p>Determines if the Add button should be disabled based on campaign selection.</p>
</dd>
<dt><a href="#handleChildCmpConnected">handleChildCmpConnected(event)</a></dt>
<dd><p>Handles the event when a child component is connected.</p>
</dd>
<dt><a href="#handleChildCmpDisconnected">handleChildCmpDisconnected(event)</a></dt>
<dd><p>Handles the disconnection of child components, setting the property to undefined.</p>
</dd>
<dt><a href="#handleCampaignCreated">handleCampaignCreated(event)</a></dt>
<dd><p>Handles the creation of a new campaign.</p>
</dd>
<dt><a href="#toggleAddCampaignScreen">toggleAddCampaignScreen()</a></dt>
<dd><p>Toggles the visibility of the Add Campaign screen.</p>
</dd>
<dt><a href="#handleSelectedCampaign">handleSelectedCampaign(event)</a></dt>
<dd><p>Handles the selection of a campaign.</p>
</dd>
<dt><a href="#handleAddToCampaign">handleAddToCampaign()</a></dt>
<dd><p>Adds the person to the selected campaign or campaign.</p>
</dd>
<dt><a href="#handleAddMemberToCampaign">handleAddMemberToCampaign()</a></dt>
<dd><p>Adds a member to the selected campaign.</p>
</dd>
<dt><a href="#handleUpdateCampaign">handleUpdateCampaign()</a></dt>
<dd><p>Updates the selected campaign with the new person added.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Closes the component and emits a close event.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Starts the animation on the given element.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop animation for the given event target.</p>
</dd>
<dt><a href="#appSettings">appSettings()</a> -- <code>Object</code></dt>
<dd><p>Getter for the application settings.</p>
</dd>
<dt><a href="#appSettings">appSettings(value)</a></dt>
<dd><p>Setter for the application settings, updates call results based on the new settings.</p>
</dd>
<dt><a href="#options">options()</a> -- <code>Array</code></dt>
<dd><p>Getter for options property that returns the list of available options.</p>
</dd>
<dt><a href="#options">options(value)</a></dt>
<dd><p>Setter for options property that updates the list of available options.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#handleInputChange">handleInputChange(event)</a></dt>
<dd><p>Updates the value of a call result based on user input.</p>
</dd>
<dt><a href="#handleColorChange">handleColorChange(event)</a></dt>
<dd><p>Changes the color of a specific call result item.</p>
</dd>
<dt><a href="#handleDelete">handleDelete(event)</a></dt>
<dd><p>Deletes a call result item based on its index.</p>
</dd>
<dt><a href="#handleAdd">handleAdd()</a></dt>
<dd><p>Adds a new call result item with default values.</p>
</dd>
<dt><a href="#saveGlobalSettings">saveGlobalSettings()</a></dt>
<dd><p>Saves the current settings by storing the selected objects and dispatches a close event.</p>
</dd>
<dt><a href="#validateValues">validateValues()</a> -- <code>Boolean</code></dt>
<dd><p>Validates the values in &#39;callResults&#39;. Ensures that there is at least one item present and that all items have non-empty values, showing toast messages for any validation errors.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Dispatches a close event to signal that the component should be closed.</p>
</dd>
<dt><a href="#handleUpdateParentSettings">handleUpdateParentSettings()</a></dt>
<dd><p>Dispatches an event to update parent component settings with the current application settings.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Prepares the start of an animation.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop of an animation.</p>
</dd>
<dt><a href="#handleInput">handleInput(event)</a></dt>
<dd><p>Handles changes in input fields and updates the record object with new values.</p>
</dd>
<dt><a href="#handleConfirm">handleConfirm()</a> -- <code>void</code></dt>
<dd><p>Dispatches a custom event called &#39;confirm&#39; with the status as the event detail.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Dispatches a &#39;close&#39; event to notify parent components or listeners.</p>
</dd>
<dt><a href="#selectedCampaign">selectedCampaign()</a> -- <code>Object</code></dt>
<dd><p>Getter for the selectedCampaign value.</p>
</dd>
<dt><a href="#selectedCampaign">selectedCampaign(value)</a></dt>
<dd><p>Setter for the selectedCampaign value.</p>
</dd>
<dt><a href="#appSettings">appSettings()</a> -- <code>Object</code></dt>
<dd><p>Getter for the application settings.</p>
</dd>
<dt><a href="#appSettings">appSettings(value)</a></dt>
<dd><p>Setter for the application settings, updates call results based on the new settings.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#disconnectedCallback">disconnectedCallback()</a></dt>
<dd><p>This method is triggered when the component is removed from the DOM.</p>
</dd>
<dt><a href="#handleChildCmpConnected">handleChildCmpConnected(event)</a></dt>
<dd><p>Handles the connection of child components, associating the event target with a property.</p>
</dd>
<dt><a href="#handleChildCmpDisconnected">handleChildCmpDisconnected(event)</a></dt>
<dd><p>Handles the disconnection of child components, setting the property to undefined.</p>
</dd>
<dt><a href="#handleNameClick">handleNameClick(event)</a> -- <code>void</code></dt>
<dd><p>Handles the click event and navigating to the record page.</p>
</dd>
<dt><a href="#handleSelectedCampaign">handleSelectedCampaign(event)</a></dt>
<dd><p>Processes the selection of a campaign, including fetching related campaign members and updating campaign statuses.</p>
</dd>
<dt><a href="#setSelectedCampaign">setSelectedCampaign(temp)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Asynchronously sets the selected campaign state to a new value, ensuring state consistency.</p>
</dd>
<dt><a href="#fetchCampaignMembers">fetchCampaignMembers(campaignId)</a> -- <code>Promise</code></dt>
<dd><p>Fetches campaign members for the selected campaign.</p>
</dd>
<dt><a href="#fetchQuickCampaignByCampaignId">fetchQuickCampaignByCampaignId(campaignId)</a> -- <code>Promise</code></dt>
<dd><p>Fetches the quick campaign associated with the selected campaign.</p>
</dd>
<dt><a href="#handleCampaignDifferences">handleCampaignDifferences(temp, selectedCampaign)</a></dt>
<dd><p>Handles the differences between the selected campaign and the fetched quick campaign.</p>
</dd>
<dt><a href="#handleCreateQuickCampaign">handleCreateQuickCampaign()</a></dt>
<dd><p>Creates a new quick campaign record for the selected campaign.</p>
</dd>
<dt><a href="#handleCallCampaign">handleCallCampaign()</a></dt>
<dd><p>Triggers an event to start the calling process for the current selected campaign.</p>
</dd>
<dt><a href="#handleTextCampaign">handleTextCampaign()</a></dt>
<dd><p>Triggers an event to start the texting campaign process for the current selected campaign.</p>
</dd>
<dt><a href="#handleUpdateCampaign">handleUpdateCampaign(callingPersonId)</a></dt>
<dd><p>Invokes status update processes for campaign items, optionally focusing on a specific calling person by ID.</p>
</dd>
<dt><a href="#isSalesforceCampaign">isSalesforceCampaign()</a> -- <code>Boolean</code></dt>
<dd><p>Indicates whether the selected campaign is a Salesforce campaign.</p>
</dd>
<dt><a href="#disableCampaignOptions">disableCampaignOptions()</a> -- <code>Boolean</code></dt>
<dd><p>Computes a boolean value to enable or disable campaign options based on edit mode and campaign ID presence.</p>
</dd>
<dt><a href="#disableCallCampaignButton">disableCallCampaignButton()</a> -- <code>Boolean</code></dt>
<dd><p>Computes a boolean value to enable or disable the Call Campaign button based on campaign JSON presence.</p>
</dd>
<dt><a href="#disableCreateButton">disableCreateButton()</a> -- <code>Boolean</code></dt>
<dd><p>Computes a boolean value to enable or disable the Edit Campaign button based on the edit mode.</p>
</dd>
<dt><a href="#handleCampaignTypeChanged">handleCampaignTypeChanged(event)</a></dt>
<dd><p>Handles the click event and toggles the edit mode.</p>
</dd>
<dt><a href="#disableTextCampaignButton">disableTextCampaignButton()</a> -- <code>Boolean</code></dt>
<dd><p>Computes a boolean value to enable or disable the Text Campaign button based on campaign JSON presence.</p>
</dd>
<dt><a href="#handleUpdateQuickCampaignRecord">handleUpdateQuickCampaignRecord()</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Updates the user record with SIP credentials.</p>
</dd>
<dt><a href="#handleAddMembersToCampaign">handleAddMembersToCampaign()</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the addition of new members to the selected campaign.</p>
</dd>
<dt><a href="#handleCancelSave">handleCancelSave()</a></dt>
<dd><p>Cancels the save operation and reverts the campaign changes.</p>
</dd>
<dt><a href="#handleUpdateCampaignItemsStatuses">handleUpdateCampaignItemsStatuses(callingPersonId)</a></dt>
<dd><p>Handles the update of campaign items&#39; statuses, optionally scrolling to a specific calling person.</p>
</dd>
<dt><a href="#scrollToElement">scrollToElement(element)</a></dt>
<dd><p>Scrolls the main content to the provided element.</p>
</dd>
<dt><a href="#handleContactClicked">handleContactClicked(event)</a></dt>
<dd><p>Handles the click event on a contact item.</p>
</dd>
<dt><a href="#handleDragStart">handleDragStart(event)</a></dt>
<dd><p>Handles the dragstart event on a campaign item.</p>
</dd>
<dt><a href="#handleDragOver">handleDragOver(event)</a></dt>
<dd><p>Handles the dragover event on a campaign item.</p>
</dd>
<dt><a href="#handleDragEnter">handleDragEnter(event)</a></dt>
<dd><p>Handles the dragenter event on a campaign item.</p>
</dd>
<dt><a href="#handleDragLeave">handleDragLeave(event)</a></dt>
<dd><p>Handles the dragleave event on a campaign item.</p>
</dd>
<dt><a href="#handleDragEnd">handleDragEnd(event)</a></dt>
<dd><p>Handles the dragend event on a campaign item.</p>
</dd>
<dt><a href="#handleDrop">handleDrop(event)</a></dt>
<dd><p>Handles the drop event on a campaign item.</p>
</dd>
<dt><a href="#handleDeleteCampaignItem">handleDeleteCampaignItem(event)</a></dt>
<dd><p>Handles the deletion of a campaign item.</p>
</dd>
<dt><a href="#handleResetStatus">handleResetStatus(event)</a></dt>
<dd><p>Resets the status of a campaign item.</p>
</dd>
<dt><a href="#handleShowDetails">handleShowDetails(event)</a></dt>
<dd><p>Shows the details of a campaign item.</p>
</dd>
<dt><a href="#handleHideDetails">handleHideDetails(event)</a></dt>
<dd><p>Hides the details of a campaign item.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Prepares the start of an animation.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop of an animation.</p>
</dd>
<dt><a href="#handleExit">handleExit()</a></dt>
<dd><p>Emits an event to exit the settings interface.</p>
</dd>
<dt><a href="#toggleAddCampaignScreen">toggleAddCampaignScreen()</a></dt>
<dd><p>Allows users to either show or hide the Add Campaign screen, facilitating the addition of a new campaign.</p>
</dd>
<dt><a href="#handleEditCampaign">handleEditCampaign()</a></dt>
<dd><p>Sets the campaign that is about to be edited as the current selected campaign without changes and enables the edit mode.</p>
</dd>
<dt><a href="#toggleDeleteConfirmation">toggleDeleteConfirmation()</a></dt>
<dd><p>Allows users to confirm or cancel the deletion of a campaign item by showing or hiding the delete confirmation modal.</p>
</dd>
<dt><a href="#handleRecordCreatedEvent">handleRecordCreatedEvent(event)</a></dt>
<dd><p>Updates the selected campaign with the new record&#39;s details and toggles the Add Campaign screen&#39;s visibility.</p>
</dd>
<dt><a href="#handleMemberSelected">handleMemberSelected(event)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Updates the selected campaign with the new record&#39;s details and fetches the associated quick campaign.</p>
</dd>
<dt><a href="#clearMemberLookup">clearMemberLookup()</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Clears the member lookup component and resets all relevant fields.</p>
</dd>
<dt><a href="#handleRecordDeleteEvent">handleRecordDeleteEvent()</a></dt>
<dd><p>Handles the deletion of a campaign item, refreshes the campaign list, displays a success message, and toggles the delete confirmation modal.</p>
</dd>
<dt><a href="#appSettings">appSettings()</a> -- <code>Object</code></dt>
<dd><p>Getter for the application settings.</p>
</dd>
<dt><a href="#appSettings">appSettings(value)</a></dt>
<dd><p>Setter for the application settings, updates call results based on the new settings.</p>
</dd>
<dt><a href="#handleSelectedObjects">handleSelectedObjects()</a></dt>
<dd><p>Updates the selected objects from the application settings.</p>
</dd>
<dt><a href="#restrictedSettings">restrictedSettings()</a> -- <code>Boolean</code></dt>
<dd><p>Getter that determines if settings are restricted based on the admin status of the user.</p>
</dd>
<dt><a href="#options">options()</a> -- <code>Array</code></dt>
<dd><p>Getter for options property that returns the list of available options.</p>
</dd>
<dt><a href="#options">options(value)</a></dt>
<dd><p>Setter for options property that updates the list of available options.</p>
</dd>
<dt><a href="#isAdmin">isAdmin()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the admin status.</p>
</dd>
<dt><a href="#isAdmin">isAdmin(value)</a></dt>
<dd><p>Setter for the admin status.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#handleChange">handleChange(event)</a></dt>
<dd><p>Handles change events on the component, updating the list of selected objects.</p>
</dd>
<dt><a href="#saveGlobalSettings">saveGlobalSettings()</a></dt>
<dd><p>Saves the current settings by storing the selected objects and dispatches a close event.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Dispatches a close event to signal that the component should be closed.</p>
</dd>
<dt><a href="#handleUpdateParentSettings">handleUpdateParentSettings()</a></dt>
<dd><p>Dispatches an event to update parent component settings with the current application settings.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Prepares the start of an animation.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop of an animation.</p>
</dd>
<dt><a href="#devices">devices()</a> -- <code>Object</code> | <code>Object</code></dt>
<dd><p>Getter for the list of devices.</p>
</dd>
<dt><a href="#devices">devices(value)</a> -- <code>void</code></dt>
<dd><p>Setter for the list of devices.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#loadDevices">loadDevices()</a> -- <code>void</code></dt>
<dd><p>Fetches the list of devices.</p>
</dd>
<dt><a href="#handleChangeSpeaker">handleChangeSpeaker(event)</a> -- <code>void</code></dt>
<dd><p>Handles the change event for the speaker dropdown.</p>
</dd>
<dt><a href="#handleChangeMicrophone">handleChangeMicrophone(event)</a> -- <code>void</code></dt>
<dd><p>Handles the change event for the microphone dropdown.</p>
</dd>
<dt><a href="#handleSave">handleSave()</a></dt>
<dd><p>Dispatches an event to update the devices.</p>
</dd>
<dt><a href="#handleDispatchUpdateDevices">handleDispatchUpdateDevices()</a></dt>
<dd><p>Dispatches an event to update the devices.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Dispatches an event to close the modal.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Starts the animation on the given element.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop animation for the given event target.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#handleClick">handleClick(event)</a></dt>
<dd><p>Captures the ID of the clicked button, updates the selected button state, and dispatches a &#39;itemselected&#39; custom event with the clicked button&#39;s ID as detail.</p>
</dd>
<dt><a href="#records">records(value)</a></dt>
<dd><p>Setter for the records property.</p>
</dd>
<dt><a href="#records">records()</a> -- <code>Object</code></dt>
<dd><p>Getter for the records property.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#handleChildCmpConnected">handleChildCmpConnected(event)</a></dt>
<dd><p>Handles the event when a child component is connected.</p>
</dd>
<dt><a href="#handleChildCmpDisconnected">handleChildCmpDisconnected(event)</a></dt>
<dd><p>Handles the disconnection of child components, setting the property to undefined.</p>
</dd>
<dt><a href="#initializeRecordsSelection">initializeRecordsSelection()</a> -- <code>void</code></dt>
<dd><p>Initializes the records selection based on the <code>shouldSelectAll</code> property.</p>
</dd>
<dt><a href="#handleSelectAll">handleSelectAll(event)</a> -- <code>void</code></dt>
<dd><p>Handles the event when the user clicks the &#39;Select All&#39; checkbox.</p>
</dd>
<dt><a href="#handleCheckboxChange">handleCheckboxChange(event)</a> -- <code>void</code></dt>
<dd><p>Handles the change event when a checkbox is clicked.</p>
</dd>
<dt><a href="#handleSelectedWhatId">handleSelectedWhatId(event)</a> -- <code>void</code></dt>
<dd><p>Handles the event when a record is selected in the custom lookup component.</p>
</dd>
<dt><a href="#handleSave">handleSave()</a></dt>
<dd><p>Logs all selected records (their ID and Name) to the console.</p>
</dd>
<dt><a href="#handleSkip">handleSkip()</a></dt>
<dd><p>Dispatches a &#39;skip&#39; event to notify parent components or listeners.</p>
</dd>
<dt><a href="#handleCancel">handleCancel()</a></dt>
<dd><p>Dispatches a &#39;cancel&#39; event to notify parent components or listeners.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Prepares the start animation for the given event target.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop animation for the given event target.</p>
</dd>
<dt><a href="#handleExit">handleExit(component)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the exit action</p>
</dd>
<dt><a href="#handleQuickCampaignNavigation">handleQuickCampaignNavigation(component)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the quick campaign navigation</p>
</dd>
<dt><a href="#handleNextNavigation">handleNextNavigation(component)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the next navigation</p>
</dd>
<dt><a href="#finishNavigation">finishNavigation(component, state)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Finishes navigation</p>
</dd>
<dt><a href="#shouldShowMultipleRecords">shouldShowMultipleRecords(component)</a> -- <code>boolean</code></dt>
<dd><p>Determines if we should show the multiple records screen</p>
</dd>
<dt><a href="#shouldShowUnsavedChanges">shouldShowUnsavedChanges(component)</a> -- <code>boolean</code></dt>
<dd><p>Determines if we should show the unsaved changes screen</p>
</dd>
<dt><a href="#canShowScreens">canShowScreens(component)</a> -- <code>boolean</code></dt>
<dd><p>Determines if we can show screens</p>
</dd>
<dt><a href="#handleIdleState">handleIdleState(component, action, state)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the idle state</p>
</dd>
<dt><a href="#handleStatusScreenState">handleStatusScreenState(component, action, state)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the status screen state</p>
</dd>
<dt><a href="#handleMultipleRecordsState">handleMultipleRecordsState(component, action, state)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the multiple records state</p>
</dd>
<dt><a href="#unsavedChangesState">unsavedChangesState(component, action, state)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the unsaved changes state</p>
</dd>
<dt><a href="#handleNavigation">handleNavigation(component, action, state)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Handles the navigation</p>
</dd>
<dt><a href="#appSettings">appSettings()</a> -- <code>Object</code></dt>
<dd><p>Getter for the app settings.</p>
</dd>
<dt><a href="#appSettings">appSettings(value)</a></dt>
<dd><p>Setter for the app settings.</p>
</dd>
<dt><a href="#userData">userData()</a> -- <code>Object</code></dt>
<dd><p>Getter for the user data.</p>
</dd>
<dt><a href="#userData">userData(value)</a></dt>
<dd><p>Setter for the user data.</p>
</dd>
<dt><a href="#sidePanelEnabled">sidePanelEnabled()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the side panel enabled property.</p>
</dd>
<dt><a href="#sidePanelEnabled">sidePanelEnabled(value)</a></dt>
<dd><p>Setter for the side panel enabled property. It toggles the side panel visibility based on the value.</p>
</dd>
<dt><a href="#sidebarAvailable">sidebarAvailable()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the sidebar available property.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#disconnectedCallback">disconnectedCallback()</a></dt>
<dd><p>This method is triggered when the component is removed from the DOM.</p>
</dd>
<dt><a href="#handleSidebarChannel">handleSidebarChannel()</a></dt>
<dd><p>Lifecycle method called when component gets disconnected from DOM. It unsubscribes from the platform event channel.</p>
</dd>
<dt><a href="#wiredMessages">wiredMessages()</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Lifecycle method called when component gets disconnected from DOM. It unsubscribes from the platform event channel.</p>
</dd>
<dt><a href="#handleLoadMessages">handleLoadMessages(event)</a></dt>
<dd><p>Handles the load messages event and loads the messages for the selected person.</p>
</dd>
<dt><a href="#subscribeToPlatformEvent">subscribeToPlatformEvent()</a></dt>
<dd><p>Subscribes to a platform event channel to listen for events.</p>
</dd>
<dt><a href="#unsubscribeFromPlatformEvent">unsubscribeFromPlatformEvent()</a></dt>
<dd><p>Unsubscribes from the platform event channel to stop listening for events.</p>
</dd>
<dt><a href="#handleSMSNotification">handleSMSNotification(message)</a></dt>
<dd><p>Handles the notification of a received SMS message.</p>
</dd>
<dt><a href="#handleHideMessageSpinner">handleHideMessageSpinner()</a> -- <code>void</code></dt>
<dd><p>Hides the message spinner in the PhoneSidebarTextMessages component.</p>
</dd>
<dt><a href="#handleRefreshMessagesAfterReceive">handleRefreshMessagesAfterReceive(sender)</a></dt>
<dd><p>Refreshes the messages list after a new message is received.</p>
</dd>
<dt><a href="#handleFetchMessages">handleFetchMessages(fetchFresh)</a> -- <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Refreshes the messages list.</p>
</dd>
<dt><a href="#handleRefreshMessagesAfterSent">handleRefreshMessagesAfterSent(recordId, phone)</a></dt>
<dd><p>Refreshes the messages list after a new message is sent.</p>
</dd>
<dt><a href="#handleMessageSent">handleMessageSent(event)</a></dt>
<dd><p>Handles the message sent event and refreshes the messages list.</p>
</dd>
<dt><a href="#handleChildCmpConnected">handleChildCmpConnected(event)</a></dt>
<dd><p>Updates the current component reference when a child component is connected.</p>
</dd>
<dt><a href="#handleChildCmpDisconnected">handleChildCmpDisconnected(event)</a></dt>
<dd><p>Handles the disconnection of child components, setting the property to undefined.</p>
</dd>
<dt><a href="#sidebarClass">sidebarClass()</a> -- <code>String</code></dt>
<dd><p>Getter for the sidebar class based on the visibility of the main section.</p>
</dd>
<dt><a href="#handleToggleSideBar">handleToggleSideBar()</a> -- <code>void</code></dt>
<dd><p>Toggles the visibility of the main section and updates the sidebar icon.</p>
</dd>
<dt><a href="#handleChangeSubpage">handleChangeSubpage(event)</a></dt>
<dd><p>Handles the subpage change event and updates the selected subpage.</p>
</dd>
<dt><a href="#handleSubpageSelect">handleSubpageSelect(event)</a></dt>
<dd><p>Handles the subpage select event and updates the selected subpage.</p>
</dd>
<dt><a href="#showTextMessages">showTextMessages()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the text messages visibility based on the selected subpage.</p>
</dd>
<dt><a href="#showTranscript">showTranscript()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the transcript visibility based on the selected subpage.</p>
</dd>
<dt><a href="#showNextBestAction">showNextBestAction()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the next best action visibility based on the selected subpage.</p>
</dd>
<dt><a href="#showSurveysSection">showSurveysSection()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the surveys visibility based on the selected subpage.</p>
</dd>
<dt><a href="#handleAddPhoneToList">handleAddPhoneToList()</a></dt>
<dd><p>Handles the back to results event and updates the selected subpage.</p>
</dd>
<dt><a href="#prepareTextMessageReceiver">prepareTextMessageReceiver(data)</a></dt>
<dd><p>Prepares the person data to be added to the receivers list.</p>
</dd>
<dt><a href="#addToReceivers">addToReceivers(data)</a></dt>
<dd><p>Adds a person to the receivers list.</p>
</dd>
<dt><a href="#sendTextCampaign">sendTextCampaign(data)</a></dt>
<dd><p>Sends a text campaign to the selected person.</p>
</dd>
<dt><a href="#handleAssignPerson">handleAssignPerson()</a></dt>
<dd><p>Handles the back to results event and updates the selected subpage.</p>
</dd>
<dt><a href="#handleCloseTextWindow">handleCloseTextWindow()</a></dt>
<dd><p>Handles the back to results event and updates the selected subpage.</p>
</dd>
<dt><a href="#handlePersonSelect">handlePersonSelect()</a></dt>
<dd><p>Handles the back to results event and updates the selected subpage.</p>
</dd>
<dt><a href="#handleCallPerson">handleCallPerson()</a></dt>
<dd><p>Handles call person event.</p>
</dd>
<dt><a href="#handleMessageSend">handleMessageSend()</a></dt>
<dd><p>Handles message send event.</p>
</dd>
<dt><a href="#selectedSubpage">selectedSubpage()</a> -- <code>String</code></dt>
<dd><p>Determines which subpage is currently selected.</p>
</dd>
<dt><a href="#selectedSubpage">selectedSubpage(value)</a></dt>
<dd><p>Setter for the _selectedSubpage value.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#smsFeatureAvailable">smsFeatureAvailable()</a> -- <code>Boolean</code></dt>
<dd><p>Getter that determines if the Two Way SMS Feature is enabled.</p>
</dd>
<dt><a href="#getDisabledFeature">getDisabledFeature()</a> -- <code>Boolean</code></dt>
<dd><p>Dummy method to return false for features that are not yet ready.</p>
</dd>
<dt><a href="#textMessagesButtonClass">textMessagesButtonClass()</a> -- <code>String</code></dt>
<dd><p>Determines the class for the &#39;Text Messages&#39; button.</p>
</dd>
<dt><a href="#transcriptButtonClass">transcriptButtonClass()</a> -- <code>String</code></dt>
<dd><p>Determines the class for the &#39;Transcript&#39; button.</p>
</dd>
<dt><a href="#nextBestActionClass">nextBestActionClass()</a> -- <code>String</code></dt>
<dd><p>Determines the class for the &#39;Next Best Action&#39; button.</p>
</dd>
<dt><a href="#otherSectionClass">otherSectionClass()</a> -- <code>String</code></dt>
<dd><p>Determines the class for the &#39;Surveys&#39; button.</p>
</dd>
<dt><a href="#handleClick">handleClick()</a> -- <code>String</code></dt>
<dd><p>Determines the class for the &#39;Settings&#39; button.</p>
</dd>
<dt><a href="#appSettings">appSettings()</a> -- <code>Object</code></dt>
<dd><p>Getter for the app settings.</p>
</dd>
<dt><a href="#appSettings">appSettings(value)</a></dt>
<dd><p>Setter for the app settings.</p>
</dd>
<dt><a href="#userData">userData()</a> -- <code>Object</code></dt>
<dd><p>Getter for the user data.</p>
</dd>
<dt><a href="#userData">userData(value)</a></dt>
<dd><p>Setter for the user data.</p>
</dd>
<dt><a href="#textMessagesConfigurated">textMessagesConfigurated()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the text message configuration.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#disconnectedCallback">disconnectedCallback()</a></dt>
<dd><p>This method is triggered when the component is removed from the DOM.</p>
</dd>
<dt><a href="#selectedPerson">selectedPerson()</a></dt>
<dd><p>Handles selecting a person from the list.</p>
</dd>
<dt><a href="#selectedPerson">selectedPerson(value)</a></dt>
<dd><p>Setter for the selected person.</p>
</dd>
<dt><a href="#receivers">receivers()</a></dt>
<dd><p>Getter for the list of receivers.</p>
</dd>
<dt><a href="#receivers">receivers(value)</a></dt>
<dd><p>Setter for the list of receivers.</p>
</dd>
<dt><a href="#handleMessageSent">handleMessageSent(event)</a></dt>
<dd><p>Handles the event to show the spinner.</p>
</dd>
<dt><a href="#handleChildCmpConnected">handleChildCmpConnected(event)</a></dt>
<dd><p>Updates the current component reference when a child component is connected.</p>
</dd>
<dt><a href="#handleChildCmpDisconnected">handleChildCmpDisconnected(event)</a></dt>
<dd><p>Handles the disconnection of child components, setting the property to undefined.</p>
</dd>
<dt><a href="#handlePersonSelect">handlePersonSelect(event)</a> -- <code>void</code></dt>
<dd><p>Handles person selection.</p>
</dd>
<dt><a href="#handleLoadMessages">handleLoadMessages(event)</a> -- <code>void</code></dt>
<dd><p>Handles the load more messages event.</p>
</dd>
<dt><a href="#hideMessageSpinner">hideMessageSpinner()</a></dt>
<dd><p>Handles the event to show the spinner.</p>
</dd>
<dt><a href="#handleCallPerson">handleCallPerson()</a></dt>
<dd><p>Handles calling a person.</p>
</dd>
<dt><a href="#handleCloseTextWindow">handleCloseTextWindow()</a></dt>
<dd><p>Handles sending a text message to a person.</p>
</dd>
<dt><a href="#handleAddPhoneToList">handleAddPhoneToList()</a></dt>
<dd><p>Handles sending a text message to a person.</p>
</dd>
<dt><a href="#receivers">receivers()</a> -- <code>Array</code></dt>
<dd><p>Getter for the list of receivers.</p>
</dd>
<dt><a href="#receivers">receivers(value)</a></dt>
<dd><p>Setter for the list of receivers.</p>
</dd>
<dt><a href="#selectedPerson">selectedPerson()</a> -- <code>Object</code></dt>
<dd><p>Getter for the selected person.</p>
</dd>
<dt><a href="#selectedPerson">selectedPerson(value)</a></dt>
<dd><p>Setter for the selected person.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#disconnectedCallback">disconnectedCallback()</a></dt>
<dd><p>This method is triggered when the component is removed from the DOM.</p>
</dd>
<dt><a href="#handlePersonClick">handlePersonClick(event)</a></dt>
<dd><p>Handles the person click event.</p>
</dd>
<dt><a href="#getPersonItemClass">getPersonItemClass(messageId)</a> -- <code>String</code></dt>
<dd><p>Determines the class for the person item.</p>
</dd>
<dt><a href="#isAdmin">isAdmin()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the admin status.</p>
</dd>
<dt><a href="#isAdmin">isAdmin(value)</a></dt>
<dd><p>Setter for the admin status.</p>
</dd>
<dt><a href="#userData">userData()</a> -- <code>Object</code></dt>
<dd><p>Getter for the user data.</p>
</dd>
<dt><a href="#userData">userData(value)</a></dt>
<dd><p>Setter for the user data.</p>
</dd>
<dt><a href="#appSettings">appSettings()</a> -- <code>Object</code></dt>
<dd><p>Getter for the application settings.</p>
</dd>
<dt><a href="#appSettings">appSettings(value)</a></dt>
<dd><p>Setter for the application settings, updates call results based on the new settings.</p>
</dd>
<dt><a href="#decryptionKeyAvailable">decryptionKeyAvailable()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the decryption key field aviablity.</p>
</dd>
<dt><a href="#smsTwoWayFeatureAvailable">smsTwoWayFeatureAvailable()</a> -- <code>Boolean</code></dt>
<dd><p>Getter that determines if the user should see two way text messages settings.</p>
</dd>
<dt><a href="#handleSetValueForSelect">handleSetValueForSelect()</a> -- <code>void</code></dt>
<dd><p>Handles the change event for the input fields.</p>
</dd>
<dt><a href="#textMessageProvider">textMessageProvider()</a> -- <code>Object</code></dt>
<dd><p>Getter for the text messages providers list.</p>
</dd>
<dt><a href="#textMessageProvider">textMessageProvider(value)</a></dt>
<dd><p>Setter for the text messages providers list.</p>
</dd>
<dt><a href="#isProviderSelected">isProviderSelected()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the provider selected status.</p>
</dd>
<dt><a href="#handleProviderChange">handleProviderChange(event)</a></dt>
<dd><p>Event handler for when the object type dropdown value changes. Clears and updates input fields based on the selected object type.</p>
</dd>
<dt><a href="#handleUpdateInputs">handleUpdateInputs(providerName)</a></dt>
<dd><p>Updates the input fields based on the selected provider.</p>
</dd>
<dt><a href="#handleChange">handleChange(event)</a></dt>
<dd><p>Handles the change event for the input fields.</p>
</dd>
<dt><a href="#handleChangePhone">handleChangePhone(event)</a></dt>
<dd><p>Handles the change event for the phone input field.</p>
</dd>
<dt><a href="#showUserToken">showUserToken()</a> -- <code>Boolean</code></dt>
<dd><p>Getter to determine if user token field should be displayed</p>
</dd>
<dt><a href="#showApiCredentials">showApiCredentials()</a> -- <code>Boolean</code></dt>
<dd><p>Getter to determine if API credentials should be displayed</p>
</dd>
<dt><a href="#saveSettings">saveSettings(event)</a> -- <code>void</code></dt>
<dd><p>Handles the click event for the save button.</p>
</dd>
<dt><a href="#saveTextMessageSettings">saveTextMessageSettings()</a></dt>
<dd><p>Handles the click event for the save button.</p>
</dd>
<dt><a href="#saveGlobalSettings">saveGlobalSettings()</a></dt>
<dd><p>Saves the current settings by storing the selected objects and dispatches a close event.</p>
</dd>
<dt><a href="#handleInformParentTextMessagesSettings">handleInformParentTextMessagesSettings()</a></dt>
<dd><p>Dispatches an event to update parent component settings with the current text message settings.</p>
</dd>
<dt><a href="#handleUpdateParentSettings">handleUpdateParentSettings()</a></dt>
<dd><p>Dispatches an event to update parent component settings with the current application settings.</p>
</dd>
<dt><a href="#handleUpdatePhone">handleUpdatePhone(event)</a></dt>
<dd><p>Handles the click event for the cancel button.</p>
</dd>
<dt><a href="#close">close()</a></dt>
<dd><p>Dispatches a close event to signal that the component should be closed.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Starts the animation on the given element.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop animation for the given event target.</p>
</dd>
<dt><a href="#userData">userData()</a> -- <code>Object</code></dt>
<dd><p>Getter for the user data.</p>
</dd>
<dt><a href="#userData">userData(value)</a></dt>
<dd><p>Setter for the user data.</p>
</dd>
<dt><a href="#playCookie">playCookie()</a> -- <code>String</code></dt>
<dd><p>Getter for the playCookie property.</p>
</dd>
<dt><a href="#playCookie">playCookie(value)</a></dt>
<dd><p>Setter for the playCookie property.</p>
</dd>
<dt><a href="#playsessionId">playsessionId()</a> -- <code>String</code></dt>
<dd><p>Getter for the playsessionId property.</p>
</dd>
<dt><a href="#playsessionId">playsessionId(value)</a></dt>
<dd><p>Setter for the playsessionId property.</p>
</dd>
<dt><a href="#showCallButton">showCallButton()</a> -- <code>Boolean</code></dt>
<dd><p>Getter for the showCallButton property.</p>
</dd>
<dt><a href="#messages">messages()</a> -- <code>Array</code></dt>
<dd><p>Getter for the messages property.</p>
</dd>
<dt><a href="#objectIconUrl">objectIconUrl()</a> -- <code>String</code></dt>
<dd><p>Getter for the userIconUrl property.</p>
</dd>
<dt><a href="#messages">messages(value)</a></dt>
<dd><p>Setter for the messages property.</p>
</dd>
<dt><a href="#selectedPerson">selectedPerson()</a> -- <code>Object</code></dt>
<dd><p>Getter for the selectedPerson property.</p>
</dd>
<dt><a href="#selectedPerson">selectedPerson(value)</a></dt>
<dd><p>Setter for the selectedPerson property.</p>
</dd>
<dt><a href="#smsTwoWayFeatureAvailable">smsTwoWayFeatureAvailable()</a> -- <code>Boolean</code></dt>
<dd><p>Getter that determines if the user should see two way text messages.</p>
</dd>
<dt><a href="#scrollToBottom">scrollToBottom()</a></dt>
<dd><p>Scrolls to the bottom of the message history area.</p>
</dd>
<dt><a href="#connectedCallback">connectedCallback()</a></dt>
<dd><p>Lifecycle hook that gets called when the component is inserted into the DOM.</p>
</dd>
<dt><a href="#disconnectedCallback">disconnectedCallback()</a></dt>
<dd><p>This method is triggered when the component is removed from the DOM.</p>
</dd>
<dt><a href="#handlePhoneNumberChange">handlePhoneNumberChange(event)</a></dt>
<dd><p>Handles the phone number change event.</p>
</dd>
<dt><a href="#handleAddPhoneToList">handleAddPhoneToList()</a></dt>
<dd><p>Handles the add phone to list event.</p>
</dd>
<dt><a href="#charactersLeft">charactersLeft()</a> -- <code>String</code></dt>
<dd><p>Handles the character left counter.</p>
</dd>
<dt><a href="#handleOnChangeText">handleOnChangeText(event)</a></dt>
<dd><p>Handles the message text change event.</p>
</dd>
<dt><a href="#messageInputValue">messageInputValue()</a> -- <code>String</code></dt>
<dd><p>Getter for the messageInputValue property.</p>
</dd>
<dt><a href="#handleNameClick">handleNameClick()</a></dt>
<dd><p>Handles the name click event.</p>
</dd>
<dt><a href="#handleSendMessage">handleSendMessage(data)</a></dt>
<dd><p>Handles the send message event.</p>
</dd>
<dt><a href="#handleLoadMessages">handleLoadMessages()</a> -- <code>void</code></dt>
<dd><p>Handles the load more messages event.</p>
</dd>
<dt><a href="#handleSendSingleMessage">handleSendSingleMessage()</a></dt>
<dd><p>Sends a single message.</p>
</dd>
<dt><a href="#fetchFreshPersonDetailsBeforeSent">fetchFreshPersonDetailsBeforeSent(recordId)</a> -- <code>void</code></dt>
<dd><p>Fetches fresh person details before sending the message.</p>
</dd>
<dt><a href="#handleSendMessagesToCampaign">handleSendMessagesToCampaign()</a></dt>
<dd><p>Sends a message to a campaign.</p>
</dd>
<dt><a href="#handleUpdateCampaignMessages">handleUpdateCampaignMessages()</a></dt>
<dd><p>Updates the message history and task for a campaign.</p>
</dd>
<dt><a href="#fetchCampaignMembers">fetchCampaignMembers(campaignId)</a> -- <code>Promise</code></dt>
<dd><p>Fetches the campaign members.</p>
</dd>
<dt><a href="#fetchQuickCampaignById">fetchQuickCampaignById(campaignId)</a> -- <code>Promise</code></dt>
<dd><p>Fetches the quick campaign associated with the selected campaign.</p>
</dd>
<dt><a href="#sendAndUpdateMessages">sendAndUpdateMessages(payload)</a></dt>
<dd><p>Updates the message history and task.</p>
</dd>
<dt><a href="#handleInformParent">handleInformParent(cookie, sessionId, refreshImmediately)</a></dt>
<dd><p>Informs the parent component that a message has been sent.</p>
</dd>
<dt><a href="#handleTimestampClick">handleTimestampClick(event)</a> -- <code>void</code></dt>
<dd><p>Handles the timestamp click event.</p>
</dd>
<dt><a href="#startSendingSpinnerTimeout">startSendingSpinnerTimeout()</a></dt>
<dd><p>Sets a timeout to hide the sending spinner after 30 seconds</p>
</dd>
<dt><a href="#startMessageSpinnerTimeout">startMessageSpinnerTimeout()</a></dt>
<dd><p>Sets a timeout to hide the message spinner after 30 seconds</p>
</dd>
<dt><a href="#hideSendingSpinner">hideSendingSpinner()</a></dt>
<dd><p>Handles hiding the sending spinner.</p>
</dd>
<dt><a href="#hideMessageSpinner">hideMessageSpinner()</a></dt>
<dd><p>Handles hiding the message spinner.</p>
</dd>
<dt><a href="#handleCloseWindow">handleCloseWindow()</a></dt>
<dd><p>Handles the close window</p>
</dd>
<dt><a href="#handleCallClick">handleCallClick()</a></dt>
<dd><p>Handles the call click event.</p>
</dd>
<dt><a href="#showError">showError(message)</a></dt>
<dd><p>Handles the error.</p>
</dd>
<dt><a href="#handleKeyDownMessenger">handleKeyDownMessenger(event)</a></dt>
<dd><p>Handles the key down event.</p>
</dd>
<dt><a href="#handleKeyDownStartTextMsgFromInput">handleKeyDownStartTextMsgFromInput(event)</a></dt>
<dd><p>Handles the key down event for starting conversation.</p>
</dd>
<dt><a href="#handleKeyDownStartTextMsgFromNumber">handleKeyDownStartTextMsgFromNumber(event)</a></dt>
<dd><p>Handles the key down event for starting conversation.</p>
</dd>
<dt><a href="#isToAddPopulated">isToAddPopulated()</a> -- <code>Boolean</code></dt>
<dd><p>Getter that returns true if toAdd is populated.</p>
</dd>
<dt><a href="#isToRemovePopulated">isToRemovePopulated()</a> -- <code>Boolean</code></dt>
<dd><p>Getter that returns true if toRemove is populated.</p>
</dd>
<dt><a href="#handleConfirm">handleConfirm()</a> -- <code>void</code></dt>
<dd><p>Dispatches a &#39;confirm&#39; event to notify parent components or listeners.</p>
</dd>
<dt><a href="#handleClose">handleClose()</a></dt>
<dd><p>Dispatches a &#39;close&#39; event to notify parent components or listeners.</p>
</dd>
<dt><a href="#prepareStartAnimation">prepareStartAnimation(event)</a></dt>
<dd><p>Starts the animation on the given element.</p>
</dd>
<dt><a href="#prepareStopAnimation">prepareStopAnimation(event)</a></dt>
<dd><p>Prepares the stop animation for the given event target.</p>
</dd>
</dl>

<a name="module_AddNewNumber"></a>

## AddNewNumber
This module defines a Lightning Web Component for adding new phone numbers and associated records.

**Requires**: <code>module:lwc</code>, <code>module:lightning/uiRecordApi</code>, <code>module:c/utils</code>, <code>module:c/constants</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [AddNewNumber](#module_AddNewNumber)
    * [module.exports](#exp_module_AddNewNumber--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_AddNewNumber--module.exports_new)
        * [.labels](#module_AddNewNumber--module.exports+labels)
        * [.connectedCallback()](#module_AddNewNumber--module.exports+connectedCallback)
        * [.handleShowAddNewNumberForm()](#module_AddNewNumber--module.exports+handleShowAddNewNumberForm)
        * [.handleShowLinkNumberForm()](#module_AddNewNumber--module.exports+handleShowLinkNumberForm)
        * [.handleSelectCustomLookupRecord(event)](#module_AddNewNumber--module.exports+handleSelectCustomLookupRecord)
        * [.handleObjectTypeChange(event)](#module_AddNewNumber--module.exports+handleObjectTypeChange)
        * [.updateInputs()](#module_AddNewNumber--module.exports+updateInputs)
        * [.handleInput(event)](#module_AddNewNumber--module.exports+handleInput)
        * [.linkRecord()](#module_AddNewNumber--module.exports+linkRecord)
        * [.isNumberValid()](#module_AddNewNumber--module.exports+isNumberValid) -- <code>boolean</code>
        * [.sanitizeNumber(number)](#module_AddNewNumber--module.exports+sanitizeNumber) -- <code>string</code>
        * [.addRecord()](#module_AddNewNumber--module.exports+addRecord)
        * [.validateInputs()](#module_AddNewNumber--module.exports+validateInputs) -- <code>boolean</code>
        * [.prepareFields()](#module_AddNewNumber--module.exports+prepareFields) -- <code>Object</code>
        * [.handleSendRecordEvent(record)](#module_AddNewNumber--module.exports+handleSendRecordEvent)
        * [.clearInputs()](#module_AddNewNumber--module.exports+clearInputs)
        * [.handleBack()](#module_AddNewNumber--module.exports+handleBack)
        * [.close()](#module_AddNewNumber--module.exports+close)
        * [.prepareStartAnimation(event)](#module_AddNewNumber--module.exports+prepareStartAnimation)
        * [.prepareStopAnimation(event)](#module_AddNewNumber--module.exports+prepareStopAnimation)

<a name="exp_module_AddNewNumber--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_AddNewNumber--module.exports_new"></a>

#### new module.exports()
A class for adding new phone numbers and associated records like accounts, leads, and contacts.
             Provides UI interaction for choosing record types and input fields based on selection.

<a name="module_AddNewNumber--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_AddNewNumber--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+handleShowAddNewNumberForm"></a>

#### module.exports.handleShowAddNewNumberForm()
Event handler for when the user clicks on the 'Create New Record' button. Shows the form picker to choose the record type.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+handleShowLinkNumberForm"></a>

#### module.exports.handleShowLinkNumberForm()
Event handler for when the user clicks on the 'Link Existing Record' button. Shows the form picker to choose the record type.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+handleSelectCustomLookupRecord"></a>

#### module.exports.handleSelectCustomLookupRecord(event)
Listens to the event of an custom lookup record being selected and updates the selected personId parameter.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the selected custom lookup record details. |

<a name="module_AddNewNumber--module.exports+handleObjectTypeChange"></a>

#### module.exports.handleObjectTypeChange(event)
Event handler for when the object type dropdown value changes. Clears and updates input fields based on the selected object type.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the dropdown. |

<a name="module_AddNewNumber--module.exports+updateInputs"></a>

#### module.exports.updateInputs()
Updates visibility of input fields based on the selected object type. This helps in showing appropriate fields to the user for Account, Contact, or Lead.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+handleInput"></a>

#### module.exports.handleInput(event)
Event handler for user input in any of the form fields. Updates the `record` object with the new value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the input field. |

<a name="module_AddNewNumber--module.exports+linkRecord"></a>

#### module.exports.linkRecord()
Links a record by updating its fields such as 'Phone' using the salesforce 'updateRecord' method, handles the response by triggering appropriate UI feedback and closing the current view.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+isNumberValid"></a>

#### module.exports.isNumberValid() -- <code>boolean</code>
Validates a phone number against a specific pattern, ignoring whitespace and hyphens.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
**Returns**: <code>boolean</code> - - Whether the phone number is valid.  
<a name="module_AddNewNumber--module.exports+sanitizeNumber"></a>

#### module.exports.sanitizeNumber(number) -- <code>string</code>
Removes all whitespace, hyphens, and parentheses from a phone number.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
**Returns**: <code>string</code> - - The sanitized phone number.  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>string</code> | The phone number to sanitize. |

<a name="module_AddNewNumber--module.exports+addRecord"></a>

#### module.exports.addRecord()
Initiates the process to add a record in Salesforce, performs validations, and shows toast messages based on operation results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+validateInputs"></a>

#### module.exports.validateInputs() -- <code>boolean</code>
Validates the inputs based on the selected object type to ensure necessary fields are filled before creating a record. If fields are missing, constructs an error message.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
**Returns**: <code>boolean</code> - - Returns `true` if validation is successful, `false` otherwise.  
<a name="module_AddNewNumber--module.exports+prepareFields"></a>

#### module.exports.prepareFields() -- <code>Object</code>
Prepares a fields object for creating a record based on the selected object type and current input values.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
**Returns**: <code>Object</code> - - An object containing field names as keys and user input values as values.  
<a name="module_AddNewNumber--module.exports+handleSendRecordEvent"></a>

#### module.exports.handleSendRecordEvent(record)
Constructs a record object from the created Salesforce record and dispatches a 'recordcreated' event to notify parent components or listeners.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| record | <code>Object</code> | The record object returned from Salesforce after a successful record creation. |

<a name="module_AddNewNumber--module.exports+clearInputs"></a>

#### module.exports.clearInputs()
Clears the input values in the `record` object. Useful to reset the form.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+handleBack"></a>

#### module.exports.handleBack()
Clears the record values and handling back navigation.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+close"></a>

#### module.exports.close()
Dispatches a 'close' event to notify parent components or listeners and clears input fields.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  
<a name="module_AddNewNumber--module.exports+prepareStartAnimation"></a>

#### module.exports.prepareStartAnimation(event)
Prepares the start animation for the given event target.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_AddNewNumber--module.exports+prepareStopAnimation"></a>

#### module.exports.prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewNumber--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_AddNewTask"></a>

## AddNewTask
This module defines a Lightning Web Component for adding new tasks in the context of phone interactions.

**Requires**: <code>module:lwc</code>, <code>module:@salesforce/apex/PhoneAppController.createTask</code>, <code>module:c/utils</code>, <code>module:c/constants</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [AddNewTask](#module_AddNewTask)
    * [module.exports](#exp_module_AddNewTask--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_AddNewTask--module.exports_new)
        * [.dateAsString](#module_AddNewTask--module.exports+dateAsString)
        * [.labels](#module_AddNewTask--module.exports+labels)
        * [.connectedCallback()](#module_AddNewTask--module.exports+connectedCallback)
        * [.handleInputSubject(event)](#module_AddNewTask--module.exports+handleInputSubject)
        * [.handleInputDate(event)](#module_AddNewTask--module.exports+handleInputDate)
        * [.handleCreateTask()](#module_AddNewTask--module.exports+handleCreateTask)
        * [.close()](#module_AddNewTask--module.exports+close)
        * [.prepareStartAnimation(event)](#module_AddNewTask--module.exports+prepareStartAnimation)
        * [.prepareStopAnimation(event)](#module_AddNewTask--module.exports+prepareStopAnimation)

<a name="exp_module_AddNewTask--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_AddNewTask--module.exports_new"></a>

#### new module.exports()
A class for adding new tasks within the phone interactions environment. It interacts with the UI and Salesforce backend.

<a name="module_AddNewTask--module.exports+dateAsString"></a>

#### module.exports.dateAsString
Converts the activity date to a string format suitable for UI representation.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  
**Getter**:   
<a name="module_AddNewTask--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_AddNewTask--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  
<a name="module_AddNewTask--module.exports+handleInputSubject"></a>

#### module.exports.handleInputSubject(event)
Event handler that updates the task subject based on user input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the input field. |

<a name="module_AddNewTask--module.exports+handleInputDate"></a>

#### module.exports.handleInputDate(event)
Event handler that updates the activity date based on user input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the input field. |

<a name="module_AddNewTask--module.exports+handleCreateTask"></a>

#### module.exports.handleCreateTask()
Initiates the creation of a new task in Salesforce, and handles success and error scenarios.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  
<a name="module_AddNewTask--module.exports+close"></a>

#### module.exports.close()
Dispatches a 'close' event to notify parent components or listeners.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  
<a name="module_AddNewTask--module.exports+prepareStartAnimation"></a>

#### module.exports.prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="module_AddNewTask--module.exports+prepareStopAnimation"></a>

#### module.exports.prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_AddNewTask--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_CallHistory"></a>

## CallHistory
This module defines a Lightning Web Component for managing and interacting with the call history.

**Requires**: <code>module:lwc</code>, <code>module:lightning/navigation</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [CallHistory](#module_CallHistory)
    * [module.exports](#exp_module_CallHistory--module.exports) ÔçÉ <code>NavigationMixin(LightningElement)</code> --
        * [new module.exports()](#new_module_CallHistory--module.exports_new)
        * [.labels](#module_CallHistory--module.exports+labels)
        * [.callHistory()](#module_CallHistory--module.exports+callHistory) -- <code>Object</code>
        * [.callHistory(value)](#module_CallHistory--module.exports+callHistory)
        * [.connectedCallback()](#module_CallHistory--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_CallHistory--module.exports+disconnectedCallback)
        * [.handleSubjectClick(event)](#module_CallHistory--module.exports+handleSubjectClick)
        * [.handleNameClick(event)](#module_CallHistory--module.exports+handleNameClick)
        * [.handleCallRequest(event)](#module_CallHistory--module.exports+handleCallRequest)
        * [.handleScroll(event)](#module_CallHistory--module.exports+handleScroll)
        * [.handleUpdateOffsetEvent()](#module_CallHistory--module.exports+handleUpdateOffsetEvent)
        * [.handleUpdateFetchedFlag()](#module_CallHistory--module.exports+handleUpdateFetchedFlag)

<a name="exp_module_CallHistory--module.exports"></a>

### module.exports ÔçÉ <code>NavigationMixin(LightningElement)</code> --
**Kind**: Exported class  
**Extends**: <code>NavigationMixin(LightningElement)</code>  
<a name="new_module_CallHistory--module.exports_new"></a>

#### new module.exports()
A class responsible for displaying call history, managing click interactions on call subjects and names, and handling various associated events.

<a name="module_CallHistory--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_CallHistory--module.exports+callHistory"></a>

#### module.exports.callHistory() -- <code>Object</code>
Getter for the call history.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  
**Returns**: <code>Object</code> - The current call history.  
<a name="module_CallHistory--module.exports+callHistory"></a>

#### module.exports.callHistory(value)
Setter for the history, updates call history parameter based on new value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new call history. |

<a name="module_CallHistory--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  
<a name="module_CallHistory--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  
<a name="module_CallHistory--module.exports+handleSubjectClick"></a>

#### module.exports.handleSubjectClick(event)
Handles the click on the call subject and navigates to the associated Event record.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event object. |

<a name="module_CallHistory--module.exports+handleNameClick"></a>

#### module.exports.handleNameClick(event)
Handles the click on the name and navigates to the associated record.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event object. |

<a name="module_CallHistory--module.exports+handleCallRequest"></a>

#### module.exports.handleCallRequest(event)
Dispatches an event to request a call based on the clicked call data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event object. |

<a name="module_CallHistory--module.exports+handleScroll"></a>

#### module.exports.handleScroll(event)
Handles the scroll event in the calls section, checks if the user has scrolled sufficiently to request more history data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The scroll event object. |

<a name="module_CallHistory--module.exports+handleUpdateOffsetEvent"></a>

#### module.exports.handleUpdateOffsetEvent()
Dispatches an event to update the offset for fetching more call history data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  
<a name="module_CallHistory--module.exports+handleUpdateFetchedFlag"></a>

#### module.exports.handleUpdateFetchedFlag()
API method that allows external components to reset the fetched flag.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallHistory--module.exports)  
**Api**:   
<a name="module_CallingScreen"></a>

## CallingScreen
This module defines a Lightning Web Component for managing the user interface for both outgoing and incoming calls.

**Requires**: <code>module:lwc</code>, <code>module:@salesforce/resourceUrl/call\_icon</code>, <code>module:@salesforce/resourceUrl/call\_icon\_static</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [CallingScreen](#module_CallingScreen)
    * [module.exports](#exp_module_CallingScreen--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_CallingScreen--module.exports_new)
        * [.labels](#module_CallingScreen--module.exports+labels)
        * [.connectedCallback()](#module_CallingScreen--module.exports+connectedCallback)
        * [.handleAcceptCall()](#module_CallingScreen--module.exports+handleAcceptCall)
        * [.handleRejectCall()](#module_CallingScreen--module.exports+handleRejectCall)
        * [.handleContactPicked(event)](#module_CallingScreen--module.exports+handleContactPicked)
        * [.handleUpdateResultsEvent(event)](#module_CallingScreen--module.exports+handleUpdateResultsEvent)
        * [.prepareStartAnimation(event)](#module_CallingScreen--module.exports+prepareStartAnimation)
        * [.prepareStopAnimation(event)](#module_CallingScreen--module.exports+prepareStopAnimation)

<a name="exp_module_CallingScreen--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_CallingScreen--module.exports_new"></a>

#### new module.exports()
A class responsible for displaying the calling screen, managing the user interactions for accepting or rejecting calls, and handling associated events.

<a name="module_CallingScreen--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_CallingScreen--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  
<a name="module_CallingScreen--module.exports+handleAcceptCall"></a>

#### module.exports.handleAcceptCall()
Dispatches an event to notify that the call has been accepted.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  
<a name="module_CallingScreen--module.exports+handleRejectCall"></a>

#### module.exports.handleRejectCall()
Dispatches an event to notify that the call has been rejected.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  
<a name="module_CallingScreen--module.exports+handleContactPicked"></a>

#### module.exports.handleContactPicked(event)
Dispatches an event with the selected contact's data when a contact is picked.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The custom event containing details about the picked contact. |

<a name="module_CallingScreen--module.exports+handleUpdateResultsEvent"></a>

#### module.exports.handleUpdateResultsEvent(event)
Updates the search results and dispatches an event with the updated search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The custom event containing the updated search results. |

<a name="module_CallingScreen--module.exports+prepareStartAnimation"></a>

#### module.exports.prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="module_CallingScreen--module.exports+prepareStopAnimation"></a>

#### module.exports.prepareStopAnimation(event)
Stops the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CallingScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to stop animating. |

<a name="module_SpinnerUtilities"></a>

## SpinnerUtilities
This module defines utility functions for showing and hiding a spinner using the Lightning Message Service.

**Requires**: <code>module:lightning/messageService</code>, <code>module:@salesforce/messageChannel/spinnerMessageChannel\_\_c</code>  

* [SpinnerUtilities](#module_SpinnerUtilities)
    * [.showSpinner(messageContext)](#module_SpinnerUtilities.showSpinner)
    * [.hideSpinner(messageContext)](#module_SpinnerUtilities.hideSpinner)
    * [.triggerSidebarWindow(messageContext, method, person)](#module_SpinnerUtilities.triggerSidebarWindow)
    * [.campaignDataUpdated(campaignId)](#module_SpinnerUtilities.campaignDataUpdated)
    * [.sendCustomNotification(recipientsIds, targetsIds, title, body)](#module_SpinnerUtilities.sendCustomNotification)

<a name="module_SpinnerUtilities.showSpinner"></a>

### SpinnerUtilities.showSpinner(messageContext)
Publishes a message to show the spinner.

**Kind**: static method of [<code>SpinnerUtilities</code>](#module_SpinnerUtilities)  

| Param | Type | Description |
| --- | --- | --- |
| messageContext | <code>MessageContext</code> | The context of the Lightning Message Service. |

<a name="module_SpinnerUtilities.hideSpinner"></a>

### SpinnerUtilities.hideSpinner(messageContext)
Publishes a message to hide the spinner.

**Kind**: static method of [<code>SpinnerUtilities</code>](#module_SpinnerUtilities)  

| Param | Type | Description |
| --- | --- | --- |
| messageContext | <code>MessageContext</code> | The context of the Lightning Message Service. |

<a name="module_SpinnerUtilities.triggerSidebarWindow"></a>

### SpinnerUtilities.triggerSidebarWindow(messageContext, method, person)
Publishes a message to trigger the sidebar window.

**Kind**: static method of [<code>SpinnerUtilities</code>](#module_SpinnerUtilities)  

| Param | Type | Description |
| --- | --- | --- |
| messageContext | <code>MessageContext</code> | The context of the Lightning Message Service. |
| method | <code>String</code> | The method to be called in the sidebar window. |
| person | <code>Object</code> | The person object to be passed to the sidebar window. |

<a name="module_SpinnerUtilities.campaignDataUpdated"></a>

### SpinnerUtilities.campaignDataUpdated(campaignId)
Publishes a CampaignDataUpdated__e event

**Kind**: static method of [<code>SpinnerUtilities</code>](#module_SpinnerUtilities)  

| Param | Type | Description |
| --- | --- | --- |
| campaignId | <code>String</code> | The ID of the campaign that was updated. |

<a name="module_SpinnerUtilities.sendCustomNotification"></a>

### SpinnerUtilities.sendCustomNotification(recipientsIds, targetsIds, title, body)
Sends a custom notification to the specified recipients.

**Kind**: static method of [<code>SpinnerUtilities</code>](#module_SpinnerUtilities)  

| Param | Type | Description |
| --- | --- | --- |
| recipientsIds | <code>Array.&lt;String&gt;</code> | The IDs of the recipients of the notification. |
| targetsIds | <code>Array.&lt;Strin&gt;</code> | The IDs of the targets of the notification. |
| title | <code>String</code> | The title of the notification. |
| body | <code>String</code> | The body of the notification. |

<a name="module_ContactInfo"></a>

## ContactInfo
This module defines a Lightning Web Component for displaying and managing contact information.

**Requires**: <code>module:lwc</code>, <code>module:c/constants</code>, <code>module:c/customLabelsUtils</code>, <code>module:c/utils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [ContactInfo](#module_ContactInfo)
    * [module.exports](#exp_module_ContactInfo--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_ContactInfo--module.exports_new)
        * [.contact](#module_ContactInfo--module.exports+contact)
        * [.contact](#module_ContactInfo--module.exports+contact)
        * [.isSingleContact](#module_ContactInfo--module.exports+isSingleContact)
        * [.isSingleContact](#module_ContactInfo--module.exports+isSingleContact)
        * [.callInitiated](#module_ContactInfo--module.exports+callInitiated)
        * [.callInitiated](#module_ContactInfo--module.exports+callInitiated)
        * [.callInProgress](#module_ContactInfo--module.exports+callInProgress)
        * [.callInProgress](#module_ContactInfo--module.exports+callInProgress)
        * [.isEveythingLoaded](#module_ContactInfo--module.exports+isEveythingLoaded)
        * [.showAddToCmpBtn](#module_ContactInfo--module.exports+showAddToCmpBtn)
        * [.disableCallButton](#module_ContactInfo--module.exports+disableCallButton)
        * [.disableMessageButton](#module_ContactInfo--module.exports+disableMessageButton)
        * [.labels](#module_ContactInfo--module.exports+labels)
        * [.connectedCallback()](#module_ContactInfo--module.exports+connectedCallback)
        * [.handleNameClick(event)](#module_ContactInfo--module.exports+handleNameClick)
        * [.handleCallRequest()](#module_ContactInfo--module.exports+handleCallRequest)
        * [.handleBackToResults()](#module_ContactInfo--module.exports+handleBackToResults)
        * [.handleAddPersonToCampaign(event)](#module_ContactInfo--module.exports+handleAddPersonToCampaign)
        * [.handleSendTextMessage(event)](#module_ContactInfo--module.exports+handleSendTextMessage)
        * [.handleShowSurveyWindow(event)](#module_ContactInfo--module.exports+handleShowSurveyWindow)

<a name="exp_module_ContactInfo--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_ContactInfo--module.exports_new"></a>

#### new module.exports()
A class for managing the display of contact information, initiating calls, and handling user interactions.

<a name="module_ContactInfo--module.exports+contact"></a>

#### module.exports.contact
Gets the contact information.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+contact"></a>

#### module.exports.contact
Sets the contact information

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The contact information. |

<a name="module_ContactInfo--module.exports+isSingleContact"></a>

#### module.exports.isSingleContact
Determines if only one contact is being displayed

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+isSingleContact"></a>

#### module.exports.isSingleContact
Sets whether only one contact is being displayed

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The single contact flag |

<a name="module_ContactInfo--module.exports+callInitiated"></a>

#### module.exports.callInitiated
Determines if a call has been initiated

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+callInitiated"></a>

#### module.exports.callInitiated
Sets whether a call has been initiated

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The call initiated flag |

<a name="module_ContactInfo--module.exports+callInProgress"></a>

#### module.exports.callInProgress
Determines if a call is currently in progress

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+callInProgress"></a>

#### module.exports.callInProgress
Sets whether a call is currently in progress

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The call in progress flag |

<a name="module_ContactInfo--module.exports+isEveythingLoaded"></a>

#### module.exports.isEveythingLoaded
Checks if the contact information is loaded.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+showAddToCmpBtn"></a>

#### module.exports.showAddToCmpBtn
Checks if the contact is a lead or account or contact to show the 'Add to Campaign' button.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+disableCallButton"></a>

#### module.exports.disableCallButton
Checks if the contact phone is populated and return true if it's not to disable 'Call' button.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+disableMessageButton"></a>

#### module.exports.disableMessageButton
Checks if the contact phone is populated and sms feature is enabled.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Getter**:   
<a name="module_ContactInfo--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_ContactInfo--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
<a name="module_ContactInfo--module.exports+handleNameClick"></a>

#### module.exports.handleNameClick(event)
Handles a click on a name by navigating to its associated record page.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the navigation. |

<a name="module_ContactInfo--module.exports+handleCallRequest"></a>

#### module.exports.handleCallRequest()
Dispatches an event to notify that a call request has been made.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
<a name="module_ContactInfo--module.exports+handleBackToResults"></a>

#### module.exports.handleBackToResults()
Dispatches an event to return to the list of contacts or search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  
<a name="module_ContactInfo--module.exports+handleAddPersonToCampaign"></a>

#### module.exports.handleAddPersonToCampaign(event)
Stops event propagation and dispatches a custom event to add a person to a campaign, using this.contact parameter.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object, where the current target's dataset contains the person's details to be added. |

<a name="module_ContactInfo--module.exports+handleSendTextMessage"></a>

#### module.exports.handleSendTextMessage(event)
Handles the call request from the displayed search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The call request event. |

<a name="module_ContactInfo--module.exports+handleShowSurveyWindow"></a>

#### module.exports.handleShowSurveyWindow(event)
Handles the call request from the displayed search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_ContactInfo--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The call request event. |

<a name="module_CustomLookup"></a>

## CustomLookup
This module defines a Lightning Web Component for a custom lookup functionality in Salesforce.

**Requires**: <code>module:lwc</code>, <code>module:@salesforce/apex/CustomLookupController.fetchRecords</code>, <code>module:@salesforce/apex/CustomLookupController.getObjectInfo</code>, <code>module:lightning/messageService</code>, <code>module:@salesforce/messageChannel/refreshPageMessageChannel\_\_c</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>, <code>module:c/customLabelsUtils</code>  

* [CustomLookup](#module_CustomLookup)
    * [module.exports](#exp_module_CustomLookup--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_CustomLookup--module.exports_new)
        * [.labels](#module_CustomLookup--module.exports+labels)
        * [.objectApiName()](#module_CustomLookup--module.exports+objectApiName) -- <code>Object</code>
        * [.objectApiName(value)](#module_CustomLookup--module.exports+objectApiName)
        * [.objectsToAdditionalFields()](#module_CustomLookup--module.exports+objectsToAdditionalFields) -- <code>Object</code>
        * [.objectsToAdditionalFields(value)](#module_CustomLookup--module.exports+objectsToAdditionalFields)
        * [.connectedCallback()](#module_CustomLookup--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_CustomLookup--module.exports+disconnectedCallback)
        * [.handleSearchForRecord(recordId)](#module_CustomLookup--module.exports+handleSearchForRecord) -- <code>void</code>
        * [.label()](#module_CustomLookup--module.exports+label)
        * [.handleLoadSettings()](#module_CustomLookup--module.exports+handleLoadSettings)
        * [.handleGetObjectInfo()](#module_CustomLookup--module.exports+handleGetObjectInfo)
        * [.handleAssignObjectProperties()](#module_CustomLookup--module.exports+handleAssignObjectProperties)
        * [.methodInput()](#module_CustomLookup--module.exports+methodInput) -- <code>Object</code>
        * [.handleChangeObject()](#module_CustomLookup--module.exports+handleChangeObject)
        * [.handleDispatchEventObjectChange()](#module_CustomLookup--module.exports+handleDispatchEventObjectChange) -- <code>void</code>
        * [.handleObjectSelect(event)](#module_CustomLookup--module.exports+handleObjectSelect)
        * [.showRecentRecords()](#module_CustomLookup--module.exports+showRecentRecords) -- <code>boolean</code>
        * [.iconClass()](#module_CustomLookup--module.exports+iconClass)
        * [.fetchSobjectRecords(loadEvent)](#module_CustomLookup--module.exports+fetchSobjectRecords)
        * [.isValueSelected()](#module_CustomLookup--module.exports+isValueSelected) -- <code>boolean</code>
        * [.handleInputFocus(event)](#module_CustomLookup--module.exports+handleInputFocus)
        * [.handleChange(event)](#module_CustomLookup--module.exports+handleChange)
        * [.handleDivClick()](#module_CustomLookup--module.exports+handleDivClick)
        * [.handleCancelSelect()](#module_CustomLookup--module.exports+handleCancelSelect)
        * [.handleAddNewRecord()](#module_CustomLookup--module.exports+handleAddNewRecord)
        * [.handleRecordCreatedEvent(event)](#module_CustomLookup--module.exports+handleRecordCreatedEvent)
        * [.handleCloseNewRecordForm(event)](#module_CustomLookup--module.exports+handleCloseNewRecordForm) -- <code>boolean</code>
        * [.handleSelect(event)](#module_CustomLookup--module.exports+handleSelect)
        * [.handleSelectedDispatchEvent()](#module_CustomLookup--module.exports+handleSelectedDispatchEvent)
        * [.handleInputBlur(event)](#module_CustomLookup--module.exports+handleInputBlur)
        * [.handleRefreshDetailPage()](#module_CustomLookup--module.exports+handleRefreshDetailPage)

<a name="exp_module_CustomLookup--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_CustomLookup--module.exports_new"></a>

#### new module.exports()
A class for implementing a custom lookup functionality, fetching Salesforce records based on user input and allowing record selection.

<a name="module_CustomLookup--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_CustomLookup--module.exports+objectApiName"></a>

#### module.exports.objectApiName() -- <code>Object</code>
Getter for the objectApiName value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Returns**: <code>Object</code> - The current objectApiName object.  
**Api**:   
<a name="module_CustomLookup--module.exports+objectApiName"></a>

#### module.exports.objectApiName(value)
Setter for the objectApiName value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new objectApiName object. |

<a name="module_CustomLookup--module.exports+objectsToAdditionalFields"></a>

#### module.exports.objectsToAdditionalFields() -- <code>Object</code>
Getter for the objectsToAdditionalFields value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Returns**: <code>Object</code> - The current objectsToAdditionalFields object.  
**Api**:   
<a name="module_CustomLookup--module.exports+objectsToAdditionalFields"></a>

#### module.exports.objectsToAdditionalFields(value)
Setter for the objectsToAdditionalFields value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new objectsToAdditionalFields object. |

<a name="module_CustomLookup--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleSearchForRecord"></a>

#### module.exports.handleSearchForRecord(recordId) -- <code>void</code>
Handles the search for a record.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| recordId | <code>String</code> | The ID of the record to search for. |

<a name="module_CustomLookup--module.exports+label"></a>

#### module.exports.label()
Retrieves the user-friendly label for the associated object or UI element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleLoadSettings"></a>

#### module.exports.handleLoadSettings()
Loads settings and updates the styles for the phone app.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleGetObjectInfo"></a>

#### module.exports.handleGetObjectInfo()
Handles the retrieval of information about the provided object names from the backend.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleAssignObjectProperties"></a>

#### module.exports.handleAssignObjectProperties()
Assigns properties to the 'whatObject' based on the matched option from the list of object options.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+methodInput"></a>

#### module.exports.methodInput() -- <code>Object</code>
Constructs an input object for fetching sObject records.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Returns**: <code>Object</code> - An object containing necessary properties for the fetch operation: objectApiName, nameField, additionalField, searchString, and selectedRecordId.  
<a name="module_CustomLookup--module.exports+handleChangeObject"></a>

#### module.exports.handleChangeObject()
Toggles the visibility of the object dropdown and resets some properties related to record selection.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleDispatchEventObjectChange"></a>

#### module.exports.handleDispatchEventObjectChange() -- <code>void</code>
Dispatches an event to the parent component with information about the object change.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleObjectSelect"></a>

#### module.exports.handleObjectSelect(event)
Handles the selection of an object from the dropdown list, updates the properties of 'whatObject', and updates the settings object.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the details of the selected object. |

<a name="module_CustomLookup--module.exports+showRecentRecords"></a>

#### module.exports.showRecentRecords() -- <code>boolean</code>
Determines if there should be dropdown shown.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Returns**: <code>boolean</code> - Returns true if there are any records in the list, otherwise false.  
<a name="module_CustomLookup--module.exports+iconClass"></a>

#### module.exports.iconClass()
Returns the appropriate icon class or icon name for a given Salesforce object API name.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+fetchSobjectRecords"></a>

#### module.exports.fetchSobjectRecords(loadEvent)
Fetches Sobject records based on the provided method input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| loadEvent | <code>boolean</code> | Whether the fetch is triggered by a load event or not. |

<a name="module_CustomLookup--module.exports+isValueSelected"></a>

#### module.exports.isValueSelected() -- <code>boolean</code>
Determines if a value has been selected and the lookup is not disabled.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Returns**: <code>boolean</code> - Returns true if a value has been selected and lookup is enabled, otherwise false.  
<a name="module_CustomLookup--module.exports+handleInputFocus"></a>

#### module.exports.handleInputFocus(event)
Reacts to changes in the input field, fetching Sobject records if the search string length exceeds 2 characters.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The input event containing the current search string. |

<a name="module_CustomLookup--module.exports+handleChange"></a>

#### module.exports.handleChange(event)
Reacts to changes in the input field, fetching Sobject records if the search string length exceeds 2 characters.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The input event containing the current search string. |

<a name="module_CustomLookup--module.exports+handleDivClick"></a>

#### module.exports.handleDivClick()
Handles click events on the DIV element surrounding the search panel to ensure the panel does not close unexpectedly.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleCancelSelect"></a>

#### module.exports.handleCancelSelect()
Resets the selected record details and dispatches a 'valueselected' event without a value, indicating the value has been cleared.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleAddNewRecord"></a>

#### module.exports.handleAddNewRecord()
Handles click add new record button, showing the new record form and clearing the records list.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleRecordCreatedEvent"></a>

#### module.exports.handleRecordCreatedEvent(event)
Processes the creation of a new record and updates the calling person's details.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the created record. |

<a name="module_CustomLookup--module.exports+handleCloseNewRecordForm"></a>

#### module.exports.handleCloseNewRecordForm(event) -- <code>boolean</code>
Handles the closing of the new record form.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Returns**: <code>boolean</code> - Returns true if the record was created successfully, otherwise false.  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the created record. |

<a name="module_CustomLookup--module.exports+handleSelect"></a>

#### module.exports.handleSelect(event)
Handles the selection of a record from the list, setting the selected record ID and name, clearing the list, and dispatching an event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the details of the selected record. |

<a name="module_CustomLookup--module.exports+handleSelectedDispatchEvent"></a>

#### module.exports.handleSelectedDispatchEvent()
Dispatches an event indicating a record has been selected.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
<a name="module_CustomLookup--module.exports+handleInputBlur"></a>

#### module.exports.handleInputBlur(event)
Handles the loss of focus on the input field, clearing the records list after a delay if necessary.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The blur event. |

<a name="module_CustomLookup--module.exports+handleRefreshDetailPage"></a>

#### module.exports.handleRefreshDetailPage()
Publishes a message to refresh the detail page.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_CustomLookup--module.exports)  
**Api**:   
<a name="module_CustomLookupNewRecord"></a>

## CustomLookupNewRecord
This module defines a Lightning Web Component for creating new records with custom lookup functionality.

**Requires**: <code>module:lwc</code>, <code>module:@salesforce/apex/CustomLookupController.getPicklistValues</code>, <code>module:lightning/uiRecordApi</code>, <code>module:c/customLabelsUtils</code>, <code>module:c/utils</code>, <code>module:c/constants</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  
<a name="module_DhoneCallScreenExitScreen"></a>

## DhoneCallScreenExitScreen
This module defines a Lightning Web Component that provides an interface for either staying on or exiting the phone call screen.

**Requires**: <code>module:lwc</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [DhoneCallScreenExitScreen](#module_DhoneCallScreenExitScreen)
    * [module.exports](#exp_module_DhoneCallScreenExitScreen--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_DhoneCallScreenExitScreen--module.exports_new)
        * [.labels](#module_DhoneCallScreenExitScreen--module.exports+labels)
        * [.connectedCallback()](#module_DhoneCallScreenExitScreen--module.exports+connectedCallback)
        * [.handleCancel()](#module_DhoneCallScreenExitScreen--module.exports+handleCancel)
        * [.handleDelete()](#module_DhoneCallScreenExitScreen--module.exports+handleDelete)

<a name="exp_module_DhoneCallScreenExitScreen--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_DhoneCallScreenExitScreen--module.exports_new"></a>

#### new module.exports()
A class that handles user interactions for staying on or exiting the phone call screen.
             It provides methods to handle both actions and uses custom styles for the component.

<a name="module_DhoneCallScreenExitScreen--module.exports+labels"></a>

#### module.exports.labels
Proxy wrapper for the labelsList, providing a fallback label in case the requested label is missing.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_DhoneCallScreenExitScreen--module.exports)  
<a name="module_DhoneCallScreenExitScreen--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DhoneCallScreenExitScreen--module.exports)  
<a name="module_DhoneCallScreenExitScreen--module.exports+handleCancel"></a>

#### module.exports.handleCancel()
Dispatches an event to indicate the user's desire to stay on the phone call screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DhoneCallScreenExitScreen--module.exports)  
<a name="module_DhoneCallScreenExitScreen--module.exports+handleDelete"></a>

#### module.exports.handleDelete()
Dispatches an event to indicate the user's desire to exit the phone call screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DhoneCallScreenExitScreen--module.exports)  
<a name="module_DialPadSlider"></a>

## DialPadSlider
This module defines a Lightning Web Component for a dial pad slider in Salesforce.

**Requires**: <code>module:lwc</code>, <code>module:@salesforce/resourceUrl/erease\_icon</code>, <code>module:c/customLabelsUtils</code>  

* [DialPadSlider](#module_DialPadSlider)
    * [module.exports](#exp_module_DialPadSlider--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_DialPadSlider--module.exports_new)
        * [.labels](#module_DialPadSlider--module.exports+labels)
        * [.disconnectedCallback()](#module_DialPadSlider--module.exports+disconnectedCallback)
        * [.handleDialButtonClick(event)](#module_DialPadSlider--module.exports+handleDialButtonClick)
        * [.handleKeyUp(event)](#module_DialPadSlider--module.exports+handleKeyUp)
        * [.scrollToCursor(inputElement)](#module_DialPadSlider--module.exports+scrollToCursor)
        * [.handleEraseInput()](#module_DialPadSlider--module.exports+handleEraseInput)
        * [.focusOnInput()](#module_DialPadSlider--module.exports+focusOnInput)
        * [.handleSendDTMFEvent()](#module_DialPadSlider--module.exports+handleSendDTMFEvent)
        * [.handleDialButtonClickEvent()](#module_DialPadSlider--module.exports+handleDialButtonClickEvent)

<a name="exp_module_DialPadSlider--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_DialPadSlider--module.exports_new"></a>

#### new module.exports()
A class for implementing a dial pad slider with buttons and managing user interactions, allowing users to click and generate dial inputs.

<a name="module_DialPadSlider--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  
<a name="module_DialPadSlider--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  
<a name="module_DialPadSlider--module.exports+handleDialButtonClick"></a>

#### module.exports.handleDialButtonClick(event)
Handles the click event on the dial buttons, updating the search value and dispatching the change input event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event from the dial button. |

<a name="module_DialPadSlider--module.exports+handleKeyUp"></a>

#### module.exports.handleKeyUp(event)
Handles keyup events on the input field, updating the search value and sending DTMF signals.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The keyup event from the input field. |

<a name="module_DialPadSlider--module.exports+scrollToCursor"></a>

#### module.exports.scrollToCursor(inputElement)
Scrolls the input element to ensure that the cursor is visible.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| inputElement | <code>HTMLElement</code> | The HTML input element in which the cursor needs to be visible. This method calculates the cursor's position within the element and adjusts the scroll if the cursor is not in the visible area. |

<a name="module_DialPadSlider--module.exports+handleEraseInput"></a>

#### module.exports.handleEraseInput()
Erases the last character from the search input and sets focus on the input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  
<a name="module_DialPadSlider--module.exports+focusOnInput"></a>

#### module.exports.focusOnInput()
Sets focus on the search input field.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  
<a name="module_DialPadSlider--module.exports+handleSendDTMFEvent"></a>

#### module.exports.handleSendDTMFEvent()
Dispatches an event indicating a dial button has been clicked and DTMF was triggered.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  
<a name="module_DialPadSlider--module.exports+handleDialButtonClickEvent"></a>

#### module.exports.handleDialButtonClickEvent()
Dispatches an event indicating a dial button has been clicked and the input has changed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_DialPadSlider--module.exports)  
<a name="module_featureUtils"></a>

## featureUtils
This module provides utility functions for managing feature flags in LWC components


* [featureUtils](#module_featureUtils)
    * [.initFeatures(setup)](#module_featureUtils.initFeatures)
    * [.handleCheckFeature(featureName)](#module_featureUtils.handleCheckFeature) -- <code>boolean</code>
    * [.handleThrowCustomException(message)](#module_featureUtils.handleThrowCustomException)

<a name="module_featureUtils.initFeatures"></a>

### featureUtils.initFeatures(setup)
Initializes the feature configuration with setup data

**Kind**: static method of [<code>featureUtils</code>](#module_featureUtils)  

| Param | Type | Description |
| --- | --- | --- |
| setup | <code>object</code> | The setup object containing feature flags |

<a name="module_featureUtils.handleCheckFeature"></a>

### featureUtils.handleCheckFeature(featureName) -- <code>boolean</code>
Checks if a specific feature is enabled

**Kind**: static method of [<code>featureUtils</code>](#module_featureUtils)  
**Returns**: <code>boolean</code> - - Whether the feature is enabled  

| Param | Type | Description |
| --- | --- | --- |
| featureName | <code>string</code> | The name of the feature to check |

<a name="module_featureUtils.handleThrowCustomException"></a>

### featureUtils.handleThrowCustomException(message)
Throws a custom exception with the provided message

**Kind**: static method of [<code>featureUtils</code>](#module_featureUtils)  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | The error message |

<a name="module_FooterMenu"></a>

## FooterMenu
This module defines a Lightning Web Component for a footer menu in Salesforce.

**Requires**: <code>module:lwc</code>, <code>module:c/utils</code>, <code>module:c/customLabelsUtils</code>  

* [FooterMenu](#module_FooterMenu)
    * [module.exports](#exp_module_FooterMenu--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_FooterMenu--module.exports_new)
        * [.labels](#module_FooterMenu--module.exports+labels)
        * [.connectedCallback()](#module_FooterMenu--module.exports+connectedCallback)
        * [.hasNewHistory()](#module_FooterMenu--module.exports+hasNewHistory) -- <code>boolean</code>
        * [.disableCallButton()](#module_FooterMenu--module.exports+disableCallButton) -- <code>boolean</code>
        * [.disableCallButton(value)](#module_FooterMenu--module.exports+disableCallButton)
        * [.historyCounter()](#module_FooterMenu--module.exports+historyCounter) -- <code>string</code>
        * [.animateCallButton()](#module_FooterMenu--module.exports+animateCallButton)
        * [.handleDialPad()](#module_FooterMenu--module.exports+handleDialPad)
        * [.handleCallRequestEvent(event)](#module_FooterMenu--module.exports+handleCallRequestEvent)
        * [.handleShowHomePanelEvent()](#module_FooterMenu--module.exports+handleShowHomePanelEvent)
        * [.handleToggleDialPad()](#module_FooterMenu--module.exports+handleToggleDialPad)
        * [.prepareStartAnimation(event)](#module_FooterMenu--module.exports+prepareStartAnimation)
        * [.prepareStopAnimation(event)](#module_FooterMenu--module.exports+prepareStopAnimation)

<a name="exp_module_FooterMenu--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_FooterMenu--module.exports_new"></a>

#### new module.exports()
A class for implementing a footer menu with various icons and functionalities, allowing users to interact with the dial pad, history, home, and call features.

<a name="module_FooterMenu--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_FooterMenu--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
<a name="module_FooterMenu--module.exports+hasNewHistory"></a>

#### module.exports.hasNewHistory() -- <code>boolean</code>
Checks if there's any new call history.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
**Returns**: <code>boolean</code> - Returns true if there's new call history.  
<a name="module_FooterMenu--module.exports+disableCallButton"></a>

#### module.exports.disableCallButton() -- <code>boolean</code>
Returns the status of the call button's disabled state.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
**Returns**: <code>boolean</code> - If true, the call button is disabled.  
<a name="module_FooterMenu--module.exports+disableCallButton"></a>

#### module.exports.disableCallButton(value)
Sets the status of the call button's disabled state and triggers its animation.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>boolean</code> | The value to set for the call button's disabled state. |

<a name="module_FooterMenu--module.exports+historyCounter"></a>

#### module.exports.historyCounter() -- <code>string</code>
Retrieves the history counter.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
**Returns**: <code>string</code> - Returns the history counter, maxed out at '20+' if it's more than 20.  
<a name="module_FooterMenu--module.exports+animateCallButton"></a>

#### module.exports.animateCallButton()
Triggers the animation for the call button based on its state.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
<a name="module_FooterMenu--module.exports+handleDialPad"></a>

#### module.exports.handleDialPad()
Handles the click on the dial pad and dispatches a 'showdialpad' event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
<a name="module_FooterMenu--module.exports+handleCallRequestEvent"></a>

#### module.exports.handleCallRequestEvent(event)
Handles the call request event based on the state of the call button.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The triggered event. |

<a name="module_FooterMenu--module.exports+handleShowHomePanelEvent"></a>

#### module.exports.handleShowHomePanelEvent()
Handles the click on the home icon and dispatches a 'showhomepanel' event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
<a name="module_FooterMenu--module.exports+handleToggleDialPad"></a>

#### module.exports.handleToggleDialPad()
Toggles the dial pad and dispatches a 'toggledialpad' event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  
<a name="module_FooterMenu--module.exports+prepareStartAnimation"></a>

#### module.exports.prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="module_FooterMenu--module.exports+prepareStopAnimation"></a>

#### module.exports.prepareStopAnimation(event)
Stops the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_FooterMenu--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to stop animating. |

<a name="module_HomeScreen"></a>

## HomeScreen
This module defines a Lightning Web Component for the home screen of the phone app.

**Requires**: <code>module:lwc</code>, <code>module:lightning/navigation</code>, <code>module:@salesforce/apex</code>, <code>module:lightning/messageService</code>, <code>module:c/communicationUtils</code>, <code>module:c/utils</code>, <code>module:@salesforce/messageChannel/refreshPageMessageChannel\_\_c</code>, <code>module:@salesforce/apex/PhoneAppController.getAssignedTasks</code>, <code>module:@salesforce/apex/PhoneAppController.getAssignedTasksFresh</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [HomeScreen](#module_HomeScreen)
    * [module.exports](#exp_module_HomeScreen--module.exports) ÔçÉ <code>NavigationMixin</code> --
        * [new module.exports()](#new_module_HomeScreen--module.exports_new)
        * [.labels](#module_HomeScreen--module.exports+labels)
        * [.userData()](#module_HomeScreen--module.exports+userData) -- <code>Object</code>
        * [.userData(value)](#module_HomeScreen--module.exports+userData)
        * [.connectedCallback()](#module_HomeScreen--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_HomeScreen--module.exports+disconnectedCallback)
        * [.showNoCalls()](#module_HomeScreen--module.exports+showNoCalls) -- <code>boolean</code>
        * [.handleSetInterval()](#module_HomeScreen--module.exports+handleSetInterval)
        * [.sendHideSpinnerMessage()](#module_HomeScreen--module.exports+sendHideSpinnerMessage)
        * [.wiredTasks()](#module_HomeScreen--module.exports+wiredTasks)
        * [.handleLoadMoreResults()](#module_HomeScreen--module.exports+handleLoadMoreResults)
        * [.formatDateTime(dateTimeValue)](#module_HomeScreen--module.exports+formatDateTime) -- <code>string</code>
        * [.assignTaskToList(task)](#module_HomeScreen--module.exports+assignTaskToList)
        * [.updateTaskStatuses()](#module_HomeScreen--module.exports+updateTaskStatuses)
        * [.isOverdue(dateTime)](#module_HomeScreen--module.exports+isOverdue) -- <code>boolean</code>
        * [.handleSubjectClick(event)](#module_HomeScreen--module.exports+handleSubjectClick)
        * [.handleNameClick(event)](#module_HomeScreen--module.exports+handleNameClick)
        * [.handleCallRequest(event)](#module_HomeScreen--module.exports+handleCallRequest)
        * [.handleRefreshTaskList()](#module_HomeScreen--module.exports+handleRefreshTaskList) -- <code>Promise.&lt;void&gt;</code>
        * [.handleRefreshDetailPage()](#module_HomeScreen--module.exports+handleRefreshDetailPage)

<a name="exp_module_HomeScreen--module.exports"></a>

### module.exports ÔçÉ <code>NavigationMixin</code> --
**Kind**: Exported class  
**Extends**: <code>NavigationMixin</code>  
<a name="new_module_HomeScreen--module.exports_new"></a>

#### new module.exports()
A class for managing the home screen of the phone app, displaying upcoming,
             overdue, and all calls. It also handles user interactions like loading more results
             and updates the task statuses in real-time.

<a name="module_HomeScreen--module.exports+labels"></a>

#### module.exports.labels
A proxy for handling labels and providing a default label if a label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+userData"></a>

#### module.exports.userData() -- <code>Object</code>
Getter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Returns**: <code>Object</code> - The current user data.  
<a name="module_HomeScreen--module.exports+userData"></a>

#### module.exports.userData(value)
Setter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="module_HomeScreen--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+showNoCalls"></a>

#### module.exports.showNoCalls() -- <code>boolean</code>
Determines if there should be no calls section displayed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Returns**: <code>boolean</code> - Returns true if there are any records in the list, otherwise false.  
<a name="module_HomeScreen--module.exports+handleSetInterval"></a>

#### module.exports.handleSetInterval()
Sets intervals to update the task statuses every minute.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+sendHideSpinnerMessage"></a>

#### module.exports.sendHideSpinnerMessage()
Sends a message to hide the spinner using the message context.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+wiredTasks"></a>

#### module.exports.wiredTasks()
Retrieves the assigned tasks based on the user's ID and current offset.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Wire**:   
<a name="module_HomeScreen--module.exports+handleLoadMoreResults"></a>

#### module.exports.handleLoadMoreResults()
Handles the "Load More" button interaction to load more tasks.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+formatDateTime"></a>

#### module.exports.formatDateTime(dateTimeValue) -- <code>string</code>
Formats a date-time value into a specific string representation.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Returns**: <code>string</code> - The formatted date-time string.  

| Param | Type | Description |
| --- | --- | --- |
| dateTimeValue | <code>string</code> | The date-time value to format. |

<a name="module_HomeScreen--module.exports+assignTaskToList"></a>

#### module.exports.assignTaskToList(task)
Assigns a task to its respective list based on its timing relative to the current time.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| task | <code>Object</code> | The task to be assigned. |

<a name="module_HomeScreen--module.exports+updateTaskStatuses"></a>

#### module.exports.updateTaskStatuses()
Updates the statuses of tasks by re-assigning them to their respective categories.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
<a name="module_HomeScreen--module.exports+isOverdue"></a>

#### module.exports.isOverdue(dateTime) -- <code>boolean</code>
Determines if a given date-time value represents an overdue time.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Returns**: <code>boolean</code> - True if the given date-time is overdue, false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| dateTime | <code>string</code> | The date-time value to check. |

<a name="module_HomeScreen--module.exports+handleSubjectClick"></a>

#### module.exports.handleSubjectClick(event)
Handles a click on a task subject by navigating to its record page.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the navigation. |

<a name="module_HomeScreen--module.exports+handleNameClick"></a>

#### module.exports.handleNameClick(event)
Handles a click on a name by navigating to its associated record page.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the navigation. |

<a name="module_HomeScreen--module.exports+handleCallRequest"></a>

#### module.exports.handleCallRequest(event)
Handles a call request event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the call data. |

<a name="module_HomeScreen--module.exports+handleRefreshTaskList"></a>

#### module.exports.handleRefreshTaskList() -- <code>Promise.&lt;void&gt;</code>
Refreshes the task list by re-fetching the tasks and updating their statuses. Also refreshes the detail page.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Returns**: <code>Promise.&lt;void&gt;</code> - Represents the completion of an asynchronous operation.  
**Api**:   
<a name="module_HomeScreen--module.exports+handleRefreshDetailPage"></a>

#### module.exports.handleRefreshDetailPage()
Publishes a message to refresh the detail page.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_HomeScreen--module.exports)  
**Api**:   
<a name="module_PhoneApp"></a>

## PhoneApp
This module defines a Lightning Web Component for the main phone application interface.

**Requires**: <code>module:lwc</code>, <code>module:lightning/uiRecordApi</code>, <code>module:lightning/messageService</code>, <code>module:@salesforce/apex/PhoneAppController.getUserData</code>, <code>module:@salesforce/apex/PhoneAppController.logCall</code>, <code>module:@salesforce/apex/PhoneAppController.handleSearchPhoneNumber</code>, <code>module:c/constants</code>, <code>module:c/utils</code>, <code>module:c/settingsConstants</code>, <code>module:c/customLabelsUtils</code>, <code>module:@salesforce/messageChannel/spinnerMessageChannel\_\_c</code>, <code>module:@salesforce/messageChannel/callToRecordMessageChannel\_\_c</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [PhoneApp](#module_PhoneApp)
    * [module.exports](#exp_module_PhoneApp--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_PhoneApp--module.exports_new)
        * [.readyToUse](#module_PhoneApp--module.exports+readyToUse) -- <code>boolean</code>
        * [.dataFetched](#module_PhoneApp--module.exports+dataFetched) -- <code>boolean</code>
        * [.labels](#module_PhoneApp--module.exports+labels)
        * [.connectedCallback()](#module_PhoneApp--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_PhoneApp--module.exports+disconnectedCallback)
        * [.sidebarAvailable()](#module_PhoneApp--module.exports+sidebarAvailable) -- <code>void</code>
        * [.handleLoadUrls()](#module_PhoneApp--module.exports+handleLoadUrls) -- <code>void</code>
        * [.generateSessionId()](#module_PhoneApp--module.exports+generateSessionId) -- <code>string</code>
        * [.handleAddWindowListeners()](#module_PhoneApp--module.exports+handleAddWindowListeners)
        * [.handleRemoveWindowListeners()](#module_PhoneApp--module.exports+handleRemoveWindowListeners)
        * [.handleCTIMessage(event)](#module_PhoneApp--module.exports+handleCTIMessage)
        * [.handleLoadDevices()](#module_PhoneApp--module.exports+handleLoadDevices) -- <code>void</code>
        * [.handleReorderDevices()](#module_PhoneApp--module.exports+handleReorderDevices) -- <code>void</code>
        * [.handleUpdateDevicesSettings(event)](#module_PhoneApp--module.exports+handleUpdateDevicesSettings) -- <code>void</code>
        * [.handleGetQuakkerAppSettings()](#module_PhoneApp--module.exports+handleGetQuakkerAppSettings)
        * [.handleIsUserAdmin()](#module_PhoneApp--module.exports+handleIsUserAdmin)
        * [.handleResize()](#module_PhoneApp--module.exports+handleResize)
        * [.handleSettingsChanged(event)](#module_PhoneApp--module.exports+handleSettingsChanged)
        * [.handleUpdateAgentNumber(event)](#module_PhoneApp--module.exports+handleUpdateAgentNumber)
        * [.updateDocumentStyles()](#module_PhoneApp--module.exports+updateDocumentStyles)
        * [.handleSettingsUpdate()](#module_PhoneApp--module.exports+handleSettingsUpdate)
        * [.handleGlobalStylesUpdate()](#module_PhoneApp--module.exports+handleGlobalStylesUpdate)
        * [.changeAgentStatusAura(statusName)](#module_PhoneApp--module.exports+changeAgentStatusAura) -- <code>void</code>
        * [.handleSpinnerMessage(message)](#module_PhoneApp--module.exports+handleSpinnerMessage)
        * [.handleChildCmpConnected(event)](#module_PhoneApp--module.exports+handleChildCmpConnected)
        * [.handleChildCmpDisconnected(event)](#module_PhoneApp--module.exports+handleChildCmpDisconnected)
        * [.handleNavigateToNextEvent(event)](#module_PhoneApp--module.exports+handleNavigateToNextEvent)
        * [.handleCallRequestEvent(event)](#module_PhoneApp--module.exports+handleCallRequestEvent)
        * [.handleCallPerson()](#module_PhoneApp--module.exports+handleCallPerson)
        * [.handleTextCampaignEvent(event)](#module_PhoneApp--module.exports+handleTextCampaignEvent)
        * [.handleTextMessageEvent(event)](#module_PhoneApp--module.exports+handleTextMessageEvent)
        * [.handleTerminateCallEvent()](#module_PhoneApp--module.exports+handleTerminateCallEvent)
        * [.handleHoldCallEvent()](#module_PhoneApp--module.exports+handleHoldCallEvent)
        * [.handleUnholdCallEvent()](#module_PhoneApp--module.exports+handleUnholdCallEvent)
        * [.handleMuteCallEvent()](#module_PhoneApp--module.exports+handleMuteCallEvent)
        * [.handleUnmuteCallEvent()](#module_PhoneApp--module.exports+handleUnmuteCallEvent)
        * [.handleDtmfEvent(event)](#module_PhoneApp--module.exports+handleDtmfEvent)
        * [.handleAcceptCallEvent()](#module_PhoneApp--module.exports+handleAcceptCallEvent)
        * [.handleRequestStatusChangeEvent(event)](#module_PhoneApp--module.exports+handleRequestStatusChangeEvent)
        * [.handleLogoutAgent()](#module_PhoneApp--module.exports+handleLogoutAgent)
        * [.handleMissedCallEvent(event)](#module_PhoneApp--module.exports+handleMissedCallEvent)
        * [.handleStatusChangeEvent(event)](#module_PhoneApp--module.exports+handleStatusChangeEvent)
        * [.handleNewSessionEvent(event)](#module_PhoneApp--module.exports+handleNewSessionEvent)
        * [.handleSessionStateEvent(event)](#module_PhoneApp--module.exports+handleSessionStateEvent)
        * [.handleShowQuakkerUtilityEvent()](#module_PhoneApp--module.exports+handleShowQuakkerUtilityEvent)
        * [.handleCampaignUpdate(campaignId, callingPersonId)](#module_PhoneApp--module.exports+handleCampaignUpdate)
        * [.handleSendShowQuakkerUtilityEvent(message)](#module_PhoneApp--module.exports+handleSendShowQuakkerUtilityEvent)
        * [.handleClickToCall(message)](#module_PhoneApp--module.exports+handleClickToCall)
        * [.handleCallingCampaignEnded()](#module_PhoneApp--module.exports+handleCallingCampaignEnded)
        * [.search(searchKey, event)](#module_PhoneApp--module.exports+search)
        * [.wiredUser(data, error)](#module_PhoneApp--module.exports+wiredUser)
        * [.createGloabalSettingRecord()](#module_PhoneApp--module.exports+createGloabalSettingRecord) -- <code>Promise.&lt;void&gt;</code>
        * [.handleUpdateUserSettings()](#module_PhoneApp--module.exports+handleUpdateUserSettings)
        * [.handleCredentialsProvided(event)](#module_PhoneApp--module.exports+handleCredentialsProvided)
        * [.handleRegistrationStatusEvent(event)](#module_PhoneApp--module.exports+handleRegistrationStatusEvent)
        * [.updateUserRecord()](#module_PhoneApp--module.exports+updateUserRecord) -- <code>Promise.&lt;void&gt;</code>
        * [.handleLogout()](#module_PhoneApp--module.exports+handleLogout)
        * [.handleLogCall(event)](#module_PhoneApp--module.exports+handleLogCall)
        * [.handleMinimize()](#module_PhoneApp--module.exports+handleMinimize) -- <code>void</code>

<a name="exp_module_PhoneApp--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_PhoneApp--module.exports_new"></a>

#### new module.exports()
A class for managing the main phone application interface, controlling the user interface,
             handling phone interactions, managing the call state, and handling other user interactions
             such as changing settings.

<a name="module_PhoneApp--module.exports+readyToUse"></a>

#### module.exports.readyToUse -- <code>boolean</code>
Determines if the application is ready to use based on whether WebSocket is populated and user is registered.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Returns**: <code>boolean</code> - True if the app is ready to use; false otherwise.  
**Getter**:   
<a name="module_PhoneApp--module.exports+dataFetched"></a>

#### module.exports.dataFetched -- <code>boolean</code>
Determines if necessary data has been fetched.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Returns**: <code>boolean</code> - True if data has been fetched; false otherwise.  
**Getter**:   
<a name="module_PhoneApp--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_PhoneApp--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
Lifecycle hook that gets called when the component is removed from the DOM.
Removes event listeners to prevent memory leaks.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+sidebarAvailable"></a>

#### module.exports.sidebarAvailable() -- <code>void</code>
Side panel availability getter.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleLoadUrls"></a>

#### module.exports.handleLoadUrls() -- <code>void</code>
Loads the URLs for the iframe.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+generateSessionId"></a>

#### module.exports.generateSessionId() -- <code>string</code>
Generates a unique session ID.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Returns**: <code>string</code> - A unique session ID.  
<a name="module_PhoneApp--module.exports+handleAddWindowListeners"></a>

#### module.exports.handleAddWindowListeners()
Adds event listeners to the window object.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleRemoveWindowListeners"></a>

#### module.exports.handleRemoveWindowListeners()
Removes event listeners from the window object to prevent memory leaks.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleCTIMessage"></a>

#### module.exports.handleCTIMessage(event)
Handles messages received from the CTI adapter.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>MessageEvent</code> | The message event containing the data. |

<a name="module_PhoneApp--module.exports+handleLoadDevices"></a>

#### module.exports.handleLoadDevices() -- <code>void</code>
Fetches the list of available devices and assigns the default devices.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleReorderDevices"></a>

#### module.exports.handleReorderDevices() -- <code>void</code>
Reorders the list of devices based on the default devices.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleUpdateDevicesSettings"></a>

#### module.exports.handleUpdateDevicesSettings(event) -- <code>void</code>
Handles the event when the user settings are updated.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the updated settings. |

<a name="module_PhoneApp--module.exports+handleGetQuakkerAppSettings"></a>

#### module.exports.handleGetQuakkerAppSettings()
Fetches the application settings from the Quakker app and updates the local state.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleIsUserAdmin"></a>

#### module.exports.handleIsUserAdmin()
Determines if the current user has admin privileges and updates the isAdmin state.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleResize"></a>

#### module.exports.handleResize()
Handles window resizing and updates app settings accordingly.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleSettingsChanged"></a>

#### module.exports.handleSettingsChanged(event)
Handles changes in settings from user interactions or other components.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the updated settings. |

<a name="module_PhoneApp--module.exports+handleUpdateAgentNumber"></a>

#### module.exports.handleUpdateAgentNumber(event)
Handles changes in the agent number from user interactions or other components.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the updated agent number. |

<a name="module_PhoneApp--module.exports+updateDocumentStyles"></a>

#### module.exports.updateDocumentStyles()
Updates document styles based on the application settings, particularly for call results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleSettingsUpdate"></a>

#### module.exports.handleSettingsUpdate()
Updates the settings based on the current viewport size.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleGlobalStylesUpdate"></a>

#### module.exports.handleGlobalStylesUpdate()
Updates global styles for the application based on the settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+changeAgentStatusAura"></a>

#### module.exports.changeAgentStatusAura(statusName) -- <code>void</code>
Changes the agent status in the SIP library.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| statusName | <code>string</code> | The name of the status to change to. |

<a name="module_PhoneApp--module.exports+handleSpinnerMessage"></a>

#### module.exports.handleSpinnerMessage(message)
Handles messages related to displaying or hiding the spinner.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>Object</code> | The message containing spinner visibility data. |

<a name="module_PhoneApp--module.exports+handleChildCmpConnected"></a>

#### module.exports.handleChildCmpConnected(event)
Updates the current component reference when a child component is connected.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the child component's reference. |

<a name="module_PhoneApp--module.exports+handleChildCmpDisconnected"></a>

#### module.exports.handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneApp--module.exports+handleNavigateToNextEvent"></a>

#### module.exports.handleNavigateToNextEvent(event)
Navigates to the next event when a call is completed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the navigation details. |

<a name="module_PhoneApp--module.exports+handleCallRequestEvent"></a>

#### module.exports.handleCallRequestEvent(event)
Initiates a call when a call request is received.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the phone number for the call. |

<a name="module_PhoneApp--module.exports+handleCallPerson"></a>

#### module.exports.handleCallPerson()
Initiates a call when a call request is received.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleTextCampaignEvent"></a>

#### module.exports.handleTextCampaignEvent(event)
Initiates a call when a call request is received.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the phone number for the call. |

<a name="module_PhoneApp--module.exports+handleTextMessageEvent"></a>

#### module.exports.handleTextMessageEvent(event)
Initiates a call when a call request is received.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the phone number for the call. |

<a name="module_PhoneApp--module.exports+handleTerminateCallEvent"></a>

#### module.exports.handleTerminateCallEvent()
Terminates the current call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleHoldCallEvent"></a>

#### module.exports.handleHoldCallEvent()
Puts the current call on hold.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleUnholdCallEvent"></a>

#### module.exports.handleUnholdCallEvent()
Resumes the call that was previously on hold.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleMuteCallEvent"></a>

#### module.exports.handleMuteCallEvent()
Mutes the current active call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleUnmuteCallEvent"></a>

#### module.exports.handleUnmuteCallEvent()
Unmutes the current muted call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleDtmfEvent"></a>

#### module.exports.handleDtmfEvent(event)
Handles DTMF (Dual-Tone Multi-Frequency) signals sent during a call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the DTMF signal data. |

<a name="module_PhoneApp--module.exports+handleAcceptCallEvent"></a>

#### module.exports.handleAcceptCallEvent()
Accepts an incoming call event by invoking the appropriate SIP library method.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleRequestStatusChangeEvent"></a>

#### module.exports.handleRequestStatusChangeEvent(event)
Handles agent status change requests by invoking the appropriate SIP library method.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the status change request. |

<a name="module_PhoneApp--module.exports+handleLogoutAgent"></a>

#### module.exports.handleLogoutAgent()
Handles agent logout by invoking the appropriate SIP library method.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleMissedCallEvent"></a>

#### module.exports.handleMissedCallEvent(event)
Handles missed call events.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the missed call details. |

<a name="module_PhoneApp--module.exports+handleStatusChangeEvent"></a>

#### module.exports.handleStatusChangeEvent(event)
Handles agent status change events.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the updated agent status. |

<a name="module_PhoneApp--module.exports+handleNewSessionEvent"></a>

#### module.exports.handleNewSessionEvent(event)
Handles new session events.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the new session details. |

<a name="module_PhoneApp--module.exports+handleSessionStateEvent"></a>

#### module.exports.handleSessionStateEvent(event)
Handles session state change events.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the session state details. |

<a name="module_PhoneApp--module.exports+handleShowQuakkerUtilityEvent"></a>

#### module.exports.handleShowQuakkerUtilityEvent()
Handles the show Quakker utility event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleCampaignUpdate"></a>

#### module.exports.handleCampaignUpdate(campaignId, callingPersonId)
Calls the `updateCampaignRecord` function with the campaign ID, calling person ID, and new status. Displays a toast message to indicate success or failure of the update operation.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| campaignId | <code>String</code> | The ID of the campaign to update. |
| callingPersonId | <code>String</code> | The ID of the person who is calling. |

<a name="module_PhoneApp--module.exports+handleSendShowQuakkerUtilityEvent"></a>

#### module.exports.handleSendShowQuakkerUtilityEvent(message)
Notifies the parent component about the click-to-dial event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>Object</code> | The message containing the click-to-dial data. |

<a name="module_PhoneApp--module.exports+handleClickToCall"></a>

#### module.exports.handleClickToCall(message)
Handles click-to-call messages.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>Object</code> | The message containing the click-to-call data. |

<a name="module_PhoneApp--module.exports+handleCallingCampaignEnded"></a>

#### module.exports.handleCallingCampaignEnded()
Handles the event when the calling campaign ends.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+search"></a>

#### module.exports.search(searchKey, event)
Searches for a person based on a phone number key and handles logging of the call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| searchKey | <code>string</code> | The phone number to search. |
| event | <code>Event</code> | The event containing the call details. |

<a name="module_PhoneApp--module.exports+wiredUser"></a>

#### module.exports.wiredUser(data, error)
Retrieves user data and populates it into the component.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Wire**:   

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | The user data. |
| error | <code>Object</code> | Any error that occurred during data retrieval. |

<a name="module_PhoneApp--module.exports+createGloabalSettingRecord"></a>

#### module.exports.createGloabalSettingRecord() -- <code>Promise.&lt;void&gt;</code>
Creates a global setting record for the Quakker app.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Returns**: <code>Promise.&lt;void&gt;</code> - Represents the completion of an asynchronous operation.  
<a name="module_PhoneApp--module.exports+handleUpdateUserSettings"></a>

#### module.exports.handleUpdateUserSettings()
Updates the user settings in the database.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleCredentialsProvided"></a>

#### module.exports.handleCredentialsProvided(event)
Handles the event when SIP credentials are provided.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the provided SIP credentials and websocket. |

<a name="module_PhoneApp--module.exports+handleRegistrationStatusEvent"></a>

#### module.exports.handleRegistrationStatusEvent(event)
Listens for registration status events and performs appropriate actions.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the status of the SIP registration. |

<a name="module_PhoneApp--module.exports+updateUserRecord"></a>

#### module.exports.updateUserRecord() -- <code>Promise.&lt;void&gt;</code>
Updates the user record with SIP credentials.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
**Returns**: <code>Promise.&lt;void&gt;</code> - Represents the completion of an asynchronous operation.  
<a name="module_PhoneApp--module.exports+handleLogout"></a>

#### module.exports.handleLogout()
Logs out the agent, clears the SIP credentials and updates the user record.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneApp--module.exports+handleLogCall"></a>

#### module.exports.handleLogCall(event)
Handles logging of calls.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the call to be logged. |

<a name="module_PhoneApp--module.exports+handleMinimize"></a>

#### module.exports.handleMinimize() -- <code>void</code>
Handles the event when the user clicks the minimize button.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneApp--module.exports)  
<a name="module_PhoneAppSettings"></a>

## PhoneAppSettings
This module defines a Lightning Web Component for handling phone app settings.

**Requires**: <code>module:lwc</code>, <code>module:c/customLabelsUtils</code>, <code>module:c/utils</code>, <code>module:lightning/messageService</code>, <code>module:c/communicationUtils</code>, <code>module:@salesforce/resourceUrl/close\_icon</code>, <code>module:@salesforce/resourceUrl/close\_icon\_static</code>, <code>module:@salesforce/resourceUrl/exit\_icon</code>, <code>module:@salesforce/resourceUrl/exit\_icon\_static</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  
<a name="exp_module_PhoneAppSettings--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="module_PhoneCallScreen"></a>

## PhoneCallScreen
This module defines a Lightning Web Component for managing the phone call screen.

**Requires**: <code>module:lwc</code>, <code>module:c/utils</code>, <code>module:c/constants</code>, <code>module:lightning/messageService</code>, <code>module:c/communicationUtils</code>, <code>module:@salesforce/resourceUrl/call\_icon\_static</code>, <code>module:@salesforce/resourceUrl/exit\_icon</code>, <code>module:@salesforce/resourceUrl/addtask\_icon</code>, <code>module:@salesforce/resourceUrl/addtask\_icon\_static</code>, <code>module:@salesforce/resourceUrl/addnumber\_icon</code>, <code>module:@salesforce/resourceUrl/addnumber\_icon\_static</code>, <code>module:@salesforce/resourceUrl/dialpad\_icon</code>, <code>module:@salesforce/resourceUrl/dialpad\_icon\_static</code>, <code>module:c/customLabelsUtils</code>, <code>module:@salesforce/apex/PhoneAppController.logCall</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [PhoneCallScreen](#module_PhoneCallScreen)
    * [.callingPerson](#module_PhoneCallScreen+callingPerson)
    * [.callingPerson](#module_PhoneCallScreen+callingPerson)
    * [.isSingleContact](#module_PhoneCallScreen+isSingleContact)
    * [.isSingleContact](#module_PhoneCallScreen+isSingleContact)
    * [.callInitiated](#module_PhoneCallScreen+callInitiated)
    * [.callInitiated](#module_PhoneCallScreen+callInitiated)
    * [.callInProgress](#module_PhoneCallScreen+callInProgress)
    * [.callInProgress](#module_PhoneCallScreen+callInProgress)
    * [.disableTaskBtn](#module_PhoneCallScreen+disableTaskBtn) -- <code>boolean</code>
    * [.disableInputs](#module_PhoneCallScreen+disableInputs) -- <code>boolean</code>
    * [.disableWhatIdLookup](#module_PhoneCallScreen+disableWhatIdLookup) -- <code>boolean</code>
    * [.holdButtonLabel](#module_PhoneCallScreen+holdButtonLabel) -- <code>string</code>
    * [.muteButtonLabel](#module_PhoneCallScreen+muteButtonLabel) -- <code>string</code>
    * [.noteInputValue](#module_PhoneCallScreen+noteInputValue) -- <code>string</code>
    * [.labels](#module_PhoneCallScreen+labels)
    * [.selectedCampaign()](#module_PhoneCallScreen+selectedCampaign) -- <code>Object</code>
    * [.selectedCampaign(value)](#module_PhoneCallScreen+selectedCampaign)
    * [.appSettings()](#module_PhoneCallScreen+appSettings) -- <code>Object</code>
    * [.appSettings(value)](#module_PhoneCallScreen+appSettings)
    * [.phoneNumber()](#module_PhoneCallScreen+phoneNumber) -- <code>string</code>
    * [.phoneNumber(value)](#module_PhoneCallScreen+phoneNumber)
    * [.connectedCallback()](#module_PhoneCallScreen+connectedCallback)
    * [.disconnectedCallback()](#module_PhoneCallScreen+disconnectedCallback)
    * [.beforeUnloadHandler(event)](#module_PhoneCallScreen+beforeUnloadHandler) -- <code>void</code>
    * [.handleNewSessionEvent(event)](#module_PhoneCallScreen+handleNewSessionEvent) -- <code>void</code>
    * [.handleCustomLookupSet()](#module_PhoneCallScreen+handleCustomLookupSet) -- <code>void</code>
    * [.handleFetchRelatedRecords(event)](#module_PhoneCallScreen+handleFetchRelatedRecords) -- <code>void</code>
    * [.campaignMembersStatusesResults(param0)](#module_PhoneCallScreen+campaignMembersStatusesResults)
    * [.handleChildCmpConnected(event)](#module_PhoneCallScreen+handleChildCmpConnected)
    * [.handleChildCmpDisconnected(event)](#module_PhoneCallScreen+handleChildCmpDisconnected)
    * [.handleContactPicked(event)](#module_PhoneCallScreen+handleContactPicked)
    * [.handleShowDialpad()](#module_PhoneCallScreen+handleShowDialpad)
    * [.handleSendDTMFEvent(event)](#module_PhoneCallScreen+handleSendDTMFEvent)
    * [.handleLoadTimerClass()](#module_PhoneCallScreen+handleLoadTimerClass)
    * [.handleLoadHoldButtonClass()](#module_PhoneCallScreen+handleLoadHoldButtonClass)
    * [.handleLoadMuteButtonClass()](#module_PhoneCallScreen+handleLoadMuteButtonClass)
    * [.handleLoadDialpadButtonClass()](#module_PhoneCallScreen+handleLoadDialpadButtonClass)
    * [.handleTerminateCall()](#module_PhoneCallScreen+handleTerminateCall)
    * [.changeTimerManually()](#module_PhoneCallScreen+changeTimerManually)
    * [.handleTimer(status)](#module_PhoneCallScreen+handleTimer) -- <code>void</code>
    * [.handleUpdateCampaign(status)](#module_PhoneCallScreen+handleUpdateCampaign) -- <code>void</code>
    * [.disableCallNext()](#module_PhoneCallScreen+disableCallNext) -- <code>boolean</code>
    * [.handleCallNextBtnClick()](#module_PhoneCallScreen+handleCallNextBtnClick) -- <code>void</code>
    * [.resetAllButtons()](#module_PhoneCallScreen+resetAllButtons)
    * [.startTimer()](#module_PhoneCallScreen+startTimer)
    * [.pauseTimer()](#module_PhoneCallScreen+pauseTimer)
    * [.toggleAddNumber()](#module_PhoneCallScreen+toggleAddNumber)
    * [.toggleStatusScreen()](#module_PhoneCallScreen+toggleStatusScreen)
    * [.handleNewTaskClick()](#module_PhoneCallScreen+handleNewTaskClick)
    * [.toggleNewTask()](#module_PhoneCallScreen+toggleNewTask)
    * [.handleSelectedWhatId(event)](#module_PhoneCallScreen+handleSelectedWhatId)
    * [.handleCallResultChange(event)](#module_PhoneCallScreen+handleCallResultChange)
    * [.handleUpdateCampaignItemEvent(status, endInteraction)](#module_PhoneCallScreen+handleUpdateCampaignItemEvent) -- <code>void</code>
    * [.handleButtonStyleChange(buttonName)](#module_PhoneCallScreen+handleButtonStyleChange)
    * [.handleLoadClass(elementName)](#module_PhoneCallScreen+handleLoadClass)
    * [.handleHold()](#module_PhoneCallScreen+handleHold)
    * [.handleMute()](#module_PhoneCallScreen+handleMute)
    * [.handleTerminateCallEvent()](#module_PhoneCallScreen+handleTerminateCallEvent)
    * [.handleRecordCreatedEvent(event)](#module_PhoneCallScreen+handleRecordCreatedEvent)
    * [.handleConfirmStatus(event)](#module_PhoneCallScreen+handleConfirmStatus) -- <code>void</code>
    * [.handleUpdateCampaignMemberStatus(status)](#module_PhoneCallScreen+handleUpdateCampaignMemberStatus) -- <code>void</code>
    * [.handleCancelMultipleRecords()](#module_PhoneCallScreen+handleCancelMultipleRecords) -- <code>void</code>
    * [.handleUpdateQuickCampaign()](#module_PhoneCallScreen+handleUpdateQuickCampaign) -- <code>void</code>
    * [.resetVariables()](#module_PhoneCallScreen+resetVariables)
    * [.handleOnChangeNote(event)](#module_PhoneCallScreen+handleOnChangeNote)
    * [.handleSaveMultipleTasks(event)](#module_PhoneCallScreen+handleSaveMultipleTasks) -- <code>void</code>
    * [.handleSkipSaveMultipleTasks()](#module_PhoneCallScreen+handleSkipSaveMultipleTasks) -- <code>void</code>
    * [.handleLogCall()](#module_PhoneCallScreen+handleLogCall)
    * [.handleNavigateToNextBtnClicked()](#module_PhoneCallScreen+handleNavigateToNextBtnClicked) -- <code>void</code>
    * [.handleExitEvent()](#module_PhoneCallScreen+handleExitEvent)
    * [.handleStayEvent()](#module_PhoneCallScreen+handleStayEvent)
    * [.handleCancelStatus()](#module_PhoneCallScreen+handleCancelStatus)
    * [.handleClosePhoneCallScreenEvent()](#module_PhoneCallScreen+handleClosePhoneCallScreenEvent)
    * [.handleExit()](#module_PhoneCallScreen+handleExit)
    * [.prepareStartAnimation(event)](#module_PhoneCallScreen+prepareStartAnimation)
    * [.prepareStopAnimation(event)](#module_PhoneCallScreen+prepareStopAnimation)

<a name="module_PhoneCallScreen+callingPerson"></a>

### phoneCallScreen.callingPerson
Gets the contact information.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Getter**:   
<a name="module_PhoneCallScreen+callingPerson"></a>

### phoneCallScreen.callingPerson
Sets the contact information

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The contact information. |

<a name="module_PhoneCallScreen+isSingleContact"></a>

### phoneCallScreen.isSingleContact
Determines if only one contact is being displayed

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Getter**:   
<a name="module_PhoneCallScreen+isSingleContact"></a>

### phoneCallScreen.isSingleContact
Sets whether only one contact is being displayed

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The single contact flag |

<a name="module_PhoneCallScreen+callInitiated"></a>

### phoneCallScreen.callInitiated
Determines if a call has been initiated

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Getter**:   
<a name="module_PhoneCallScreen+callInitiated"></a>

### phoneCallScreen.callInitiated
Sets whether a call has been initiated

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The call initiated flag |

<a name="module_PhoneCallScreen+callInProgress"></a>

### phoneCallScreen.callInProgress
Determines if a call is currently in progress

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Getter**:   
<a name="module_PhoneCallScreen+callInProgress"></a>

### phoneCallScreen.callInProgress
Sets whether a call is currently in progress

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The call in progress flag |

<a name="module_PhoneCallScreen+disableTaskBtn"></a>

### phoneCallScreen.disableTaskBtn -- <code>boolean</code>
Determines if the task button should be disabled.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>boolean</code> - True if the button should be disabled, false otherwise.  
**Getter**:   
<a name="module_PhoneCallScreen+disableInputs"></a>

### phoneCallScreen.disableInputs -- <code>boolean</code>
Determines if the inputs should be disabled.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>boolean</code> - True if the inputs should be disabled, false otherwise.  
**Getter**:   
<a name="module_PhoneCallScreen+disableWhatIdLookup"></a>

### phoneCallScreen.disableWhatIdLookup -- <code>boolean</code>
Determines if the WhatId functionality should be disabled.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>boolean</code> - True if WhatId functionality should be disabled, false otherwise.  
**Getter**:   
<a name="module_PhoneCallScreen+holdButtonLabel"></a>

### phoneCallScreen.holdButtonLabel -- <code>string</code>
Defines which label to show on the hold button.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>string</code> - The label to show on the hold button.  
**Getter**:   
<a name="module_PhoneCallScreen+muteButtonLabel"></a>

### phoneCallScreen.muteButtonLabel -- <code>string</code>
Defines which label to show on the mute button.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>string</code> - The label to show on the mute button.  
**Getter**:   
<a name="module_PhoneCallScreen+noteInputValue"></a>

### phoneCallScreen.noteInputValue -- <code>string</code>
Retrieves the current value of the note input.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>string</code> - The current value of the note input.  
**Getter**:   
<a name="module_PhoneCallScreen+labels"></a>

### phoneCallScreen.labels
A proxy for label list which returns a default error label if a specific label is not found.

**Kind**: instance property of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+selectedCampaign"></a>

### phoneCallScreen.selectedCampaign() -- <code>Object</code>
Getter for the selectedCampaign value.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>Object</code> - The current selectedCampaign object.  
**Api**:   
<a name="module_PhoneCallScreen+selectedCampaign"></a>

### phoneCallScreen.selectedCampaign(value)
Setter for the selectedCampaign value.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new selectedCampaign object. |

<a name="module_PhoneCallScreen+appSettings"></a>

### phoneCallScreen.appSettings() -- <code>Object</code>
Getter for the application settings.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>Object</code> - The current application settings.  
<a name="module_PhoneCallScreen+appSettings"></a>

### phoneCallScreen.appSettings(value)
Setter for the application settings, updates call results based on the new settings.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new application settings. |

<a name="module_PhoneCallScreen+phoneNumber"></a>

### phoneCallScreen.phoneNumber() -- <code>string</code>
Getter for the phoneNumber value.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>string</code> - The current phoneNumber value.  
<a name="module_PhoneCallScreen+phoneNumber"></a>

### phoneCallScreen.phoneNumber(value)
Setter for the phoneNumber value.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | The new phoneNumber value. |

<a name="module_PhoneCallScreen+connectedCallback"></a>

### phoneCallScreen.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+disconnectedCallback"></a>

### phoneCallScreen.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+beforeUnloadHandler"></a>

### phoneCallScreen.beforeUnloadHandler(event) -- <code>void</code>
Unloads the event listener for the beforeunload event.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneCallScreen+handleNewSessionEvent"></a>

### phoneCallScreen.handleNewSessionEvent(event) -- <code>void</code>
Handles the event of a new session being initiated.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the details of the new session. |

<a name="module_PhoneCallScreen+handleCustomLookupSet"></a>

### phoneCallScreen.handleCustomLookupSet() -- <code>void</code>
Sets the custom lookup objects based on the selected campaign.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleFetchRelatedRecords"></a>

### phoneCallScreen.handleFetchRelatedRecords(event) -- <code>void</code>
Handles the event of a new record being selected and updates the selected record.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the selected record's details. |

<a name="module_PhoneCallScreen+campaignMembersStatusesResults"></a>

### phoneCallScreen.campaignMembersStatusesResults(param0)
Handles the result of the getPicklistValues wire adapter for campaign member statuses.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| param0 | <code>object</code> | The result object containing error and data properties. |
| param0.error | <code>Error</code> | The error object if an error occurred during the wire adapter call. |
| param0.data | <code>object</code> | The data object containing the picklist values. |

<a name="module_PhoneCallScreen+handleChildCmpConnected"></a>

### phoneCallScreen.handleChildCmpConnected(event)
Listens to child component's connected event and initializes the corresponding variable.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the connected child component. |

<a name="module_PhoneCallScreen+handleChildCmpDisconnected"></a>

### phoneCallScreen.handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneCallScreen+handleContactPicked"></a>

### phoneCallScreen.handleContactPicked(event)
Listens to contact picked event and dispatches a custom event with the selected contact details.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the picked contact. |

<a name="module_PhoneCallScreen+handleShowDialpad"></a>

### phoneCallScreen.handleShowDialpad()
Toggles the visibility of the dial pad.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleSendDTMFEvent"></a>

### phoneCallScreen.handleSendDTMFEvent(event)
Dispatches a 'dtmf' custom event with the provided detail.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the DTMF (Dual-Tone Multi-Frequency) signal data. |

<a name="module_PhoneCallScreen+handleLoadTimerClass"></a>

### phoneCallScreen.handleLoadTimerClass()
Loads the CSS class for the timer display.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleLoadHoldButtonClass"></a>

### phoneCallScreen.handleLoadHoldButtonClass()
Loads the CSS class for the hold button.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleLoadMuteButtonClass"></a>

### phoneCallScreen.handleLoadMuteButtonClass()
Loads the CSS class for the mute button.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleLoadDialpadButtonClass"></a>

### phoneCallScreen.handleLoadDialpadButtonClass()
Loads the CSS class for the dial pad button.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleTerminateCall"></a>

### phoneCallScreen.handleTerminateCall()
Handles the termination of a call. Changes the timer background color and pauses the timer.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Api**:   
<a name="module_PhoneCallScreen+changeTimerManually"></a>

### phoneCallScreen.changeTimerManually()
Sets the timer class and background color, and updates the timer text to "Calling...".

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleTimer"></a>

### phoneCallScreen.handleTimer(status) -- <code>void</code>
Handles the timer based on the provided status.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>string</code> | The status of the timer ('failed', 'start', 'calling'). |

<a name="module_PhoneCallScreen+handleUpdateCampaign"></a>

### phoneCallScreen.handleUpdateCampaign(status) -- <code>void</code>
Updates the campaign status and performs corresponding actions.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>string</code> | The new status of the campaign. |

<a name="module_PhoneCallScreen+disableCallNext"></a>

### phoneCallScreen.disableCallNext() -- <code>boolean</code>
Determines if the call next button should be disabled.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Returns**: <code>boolean</code> - - True if the call next button should be disabled, false otherwise.  
<a name="module_PhoneCallScreen+handleCallNextBtnClick"></a>

### phoneCallScreen.handleCallNextBtnClick() -- <code>void</code>
Handles the click event of the "Call Next" button.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+resetAllButtons"></a>

### phoneCallScreen.resetAllButtons()
Resets the styles of all buttons to their default state.
This method iterates through a predefined list of button classes and applies default styling to each.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
**Api**:   
<a name="module_PhoneCallScreen+startTimer"></a>

### phoneCallScreen.startTimer()
Initiates the timer which updates every second, showing the duration of the ongoing call.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+pauseTimer"></a>

### phoneCallScreen.pauseTimer()
Pauses the timer and formats the call duration to show hours, minutes, and seconds.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+toggleAddNumber"></a>

### phoneCallScreen.toggleAddNumber()
Toggles the visibility of the add number functionality.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+toggleStatusScreen"></a>

### phoneCallScreen.toggleStatusScreen()
Toggles the visibility of the set status functionality.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleNewTaskClick"></a>

### phoneCallScreen.handleNewTaskClick()
Resets the task subject and toggles the new task view.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+toggleNewTask"></a>

### phoneCallScreen.toggleNewTask()
Toggles the visibility of the new task creation functionality.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleSelectedWhatId"></a>

### phoneCallScreen.handleSelectedWhatId(event)
Listens to the event of an WhatId being selected and updates the selected WhatId parameter.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the selected WhatId's details. |

<a name="module_PhoneCallScreen+handleCallResultChange"></a>

### phoneCallScreen.handleCallResultChange(event)
Listens to changes in fast notes and formats the note input accordingly. If certain fast note options are selected, a new task modal may be triggered.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the selected fast note's details. |

<a name="module_PhoneCallScreen+handleUpdateCampaignItemEvent"></a>

### phoneCallScreen.handleUpdateCampaignItemEvent(status, endInteraction) -- <code>void</code>
Handles the update campaign item event.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>string</code> | The status of the campaign item. |
| endInteraction | <code>boolean</code> | Indicates whether the interaction should be ended. |

<a name="module_PhoneCallScreen+handleButtonStyleChange"></a>

### phoneCallScreen.handleButtonStyleChange(buttonName)
Changes the styles of the specified button based on its current state (clicked or unclicked).

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| buttonName | <code>string</code> | The class name of the button to be styled. This method dynamically checks if the button is loaded and applies style changes based on its current state. |

<a name="module_PhoneCallScreen+handleLoadClass"></a>

### phoneCallScreen.handleLoadClass(elementName)
Dynamically loads the CSS class for a specified element.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| elementName | <code>string</code> | The name of the element for which to load the CSS class. This method uses a naming convention to determine the CSS selector and the variable name where the class is stored. |

<a name="module_PhoneCallScreen+handleHold"></a>

### phoneCallScreen.handleHold()
Toggles the hold state of the call, updating UI elements and dispatching events accordingly.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleMute"></a>

### phoneCallScreen.handleMute()
Toggles the mute state of the call, updating UI elements and dispatching events accordingly.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleTerminateCallEvent"></a>

### phoneCallScreen.handleTerminateCallEvent()
Handles the termination of a call by invoking the terminate call method and dispatching a custom event to notify of the termination.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleRecordCreatedEvent"></a>

### phoneCallScreen.handleRecordCreatedEvent(event)
Processes the creation of a new record and updates the calling person's details.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the created record. |

<a name="module_PhoneCallScreen+handleConfirmStatus"></a>

### phoneCallScreen.handleConfirmStatus(event) -- <code>void</code>
Handles the confirmation status of the phone call.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the details of the confirmation status. |

<a name="module_PhoneCallScreen+handleUpdateCampaignMemberStatus"></a>

### phoneCallScreen.handleUpdateCampaignMemberStatus(status) -- <code>void</code>
Updates the status of a Campaign Member.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>string</code> | The new status value for the Campaign Member. |

<a name="module_PhoneCallScreen+handleCancelMultipleRecords"></a>

### phoneCallScreen.handleCancelMultipleRecords() -- <code>void</code>
Handles the cancellation of multiple records and navigates to the previous screen.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleUpdateQuickCampaign"></a>

### phoneCallScreen.handleUpdateQuickCampaign() -- <code>void</code>
Updates the Quick Campaign record with the selected campaign's JSON.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+resetVariables"></a>

### phoneCallScreen.resetVariables()
Resets specific variables to their default values.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleOnChangeNote"></a>

### phoneCallScreen.handleOnChangeNote(event)
Updates the note input based on user input.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the note's text. |

<a name="module_PhoneCallScreen+handleSaveMultipleTasks"></a>

### phoneCallScreen.handleSaveMultipleTasks(event) -- <code>void</code>
Handles the event of a new task being created and updates the task subject.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the new task's details. |

<a name="module_PhoneCallScreen+handleSkipSaveMultipleTasks"></a>

### phoneCallScreen.handleSkipSaveMultipleTasks() -- <code>void</code>
Handles the event of skipping the creation of multiple tasks and exits the phone call screen.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleLogCall"></a>

### phoneCallScreen.handleLogCall()
Logs the call with provided details and shows a success or error message accordingly.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleNavigateToNextBtnClicked"></a>

### phoneCallScreen.handleNavigateToNextBtnClicked() -- <code>void</code>
Handles the click event of the "Navigate To Next" button.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleExitEvent"></a>

### phoneCallScreen.handleExitEvent()
Handles the exit event by invoking the exit method.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleStayEvent"></a>

### phoneCallScreen.handleStayEvent()
Handles the decision to stay on the current screen and hides the unsaved changes modal.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleCancelStatus"></a>

### phoneCallScreen.handleCancelStatus()
Handles the event of a status being cancelled and navigates to the previous screen.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleClosePhoneCallScreenEvent"></a>

### phoneCallScreen.handleClosePhoneCallScreenEvent()
Manages the event to close the phone call screen, ensuring there are no unsaved changes.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+handleExit"></a>

### phoneCallScreen.handleExit()
Manages the process of exiting the phone call screen, logging the call and resetting variables.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  
<a name="module_PhoneCallScreen+prepareStartAnimation"></a>

### phoneCallScreen.prepareStartAnimation(event)
Initiates the animation for a specific event target.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event that triggers the animation. |

<a name="module_PhoneCallScreen+prepareStopAnimation"></a>

### phoneCallScreen.prepareStopAnimation(event)
Stops the animation for a specific event target.

**Kind**: instance method of [<code>PhoneCallScreen</code>](#module_PhoneCallScreen)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event that stops the animation. |

<a name="module_PhoneCallScreenExitScreen"></a>

## PhoneCallScreenExitScreen
This module defines a Lightning Web Component that provides an interface for either staying on or exiting the phone call screen.

**Requires**: <code>module:lwc</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [PhoneCallScreenExitScreen](#module_PhoneCallScreenExitScreen)
    * [module.exports](#exp_module_PhoneCallScreenExitScreen--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_PhoneCallScreenExitScreen--module.exports_new)
        * [.labels](#module_PhoneCallScreenExitScreen--module.exports+labels)
        * [.connectedCallback()](#module_PhoneCallScreenExitScreen--module.exports+connectedCallback)
        * [.handleStay()](#module_PhoneCallScreenExitScreen--module.exports+handleStay)
        * [.handleExit()](#module_PhoneCallScreenExitScreen--module.exports+handleExit)

<a name="exp_module_PhoneCallScreenExitScreen--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_PhoneCallScreenExitScreen--module.exports_new"></a>

#### new module.exports()
A class that handles user interactions for staying on or exiting the phone call screen.
             It provides methods to handle both actions and uses custom styles for the component.

<a name="module_PhoneCallScreenExitScreen--module.exports+labels"></a>

#### module.exports.labels
Proxy wrapper for the labelsList, providing a fallback label in case the requested label is missing.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_PhoneCallScreenExitScreen--module.exports)  
<a name="module_PhoneCallScreenExitScreen--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneCallScreenExitScreen--module.exports)  
<a name="module_PhoneCallScreenExitScreen--module.exports+handleStay"></a>

#### module.exports.handleStay()
Dispatches an event to indicate the user's desire to stay on the phone call screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneCallScreenExitScreen--module.exports)  
<a name="module_PhoneCallScreenExitScreen--module.exports+handleExit"></a>

#### module.exports.handleExit()
Dispatches an event to indicate the user's desire to exit the phone call screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneCallScreenExitScreen--module.exports)  
<a name="module_PhoneContainer"></a>

## PhoneContainer
This module defines a Lightning Web Component for handling phone interactions.

**Requires**: <code>module:lwc</code>, <code>module:lightning/navigation</code>, <code>module:@salesforce/apex</code>, <code>module:@salesforce/resourceUrl</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:c/constants</code>, <code>module:c/utils</code>, <code>module:c/customLabelsUtils</code>  

* [PhoneContainer](#module_PhoneContainer)
    * [module.exports](#exp_module_PhoneContainer--module.exports) ÔçÉ <code>NavigationMixin</code> --
        * [new module.exports()](#new_module_PhoneContainer--module.exports_new)
        * _instance_
            * [.labels](#module_PhoneContainer--module.exports+labels)
            * [.connectedCallback()](#module_PhoneContainer--module.exports+connectedCallback)
            * [.disconnectedCallback()](#module_PhoneContainer--module.exports+disconnectedCallback)
            * [.userData()](#module_PhoneContainer--module.exports+userData) -- <code>Object</code>
            * [.userData(value)](#module_PhoneContainer--module.exports+userData)
            * [.appSettings()](#module_PhoneContainer--module.exports+appSettings) -- <code>Object</code>
            * [.appSettings(value)](#module_PhoneContainer--module.exports+appSettings)
            * [.isAdmin()](#module_PhoneContainer--module.exports+isAdmin) -- <code>Boolean</code>
            * [.isAdmin(value)](#module_PhoneContainer--module.exports+isAdmin)
            * [.devices()](#module_PhoneContainer--module.exports+devices) -- <code>Object</code>
            * [.devices(value)](#module_PhoneContainer--module.exports+devices)
            * [.defaultDevices()](#module_PhoneContainer--module.exports+defaultDevices) -- <code>Object</code>
            * [.defaultDevices(value)](#module_PhoneContainer--module.exports+defaultDevices)
            * [.handleFetchNewCampaignData(message)](#module_PhoneContainer--module.exports+handleFetchNewCampaignData)
            * [.handleUpdateAgentNumber(event)](#module_PhoneContainer--module.exports+handleUpdateAgentNumber)
            * [.handleUpdateCampaignJSON(newCampaignJSON)](#module_PhoneContainer--module.exports+handleUpdateCampaignJSON)
            * [.agentStatus()](#module_PhoneContainer--module.exports+agentStatus) -- <code>string</code>
            * [.agentStatus(value)](#module_PhoneContainer--module.exports+agentStatus)
            * [.handleChildCmpConnected(event)](#module_PhoneContainer--module.exports+handleChildCmpConnected)
            * [.handleChildCmpDisconnected(event)](#module_PhoneContainer--module.exports+handleChildCmpDisconnected)
            * [.getCallingPersonId()](#module_PhoneContainer--module.exports+getCallingPersonId) -- <code>string</code>
            * [.wiredFieldLabels()](#module_PhoneContainer--module.exports+wiredFieldLabels)
            * [.wiredcallHistory(result)](#module_PhoneContainer--module.exports+wiredcallHistory)
            * [.handleUpdateOffsetEvent()](#module_PhoneContainer--module.exports+handleUpdateOffsetEvent)
            * [.updateMissedCallsCounter()](#module_PhoneContainer--module.exports+updateMissedCallsCounter)
            * [.handleCallingPersonUpdateEvent(event)](#module_PhoneContainer--module.exports+handleCallingPersonUpdateEvent)
            * [.handleUpdateCallingPerson(event)](#module_PhoneContainer--module.exports+handleUpdateCallingPerson)
            * [.navigateToRecordDetail()](#module_PhoneContainer--module.exports+navigateToRecordDetail)
            * [.handleChangeScreen(screen)](#module_PhoneContainer--module.exports+handleChangeScreen)
            * [.handleChangeSection(section)](#module_PhoneContainer--module.exports+handleChangeSection)
            * [.setHomeScreen()](#module_PhoneContainer--module.exports+setHomeScreen)
            * [.setPhoneCallScreen()](#module_PhoneContainer--module.exports+setPhoneCallScreen)
            * [.setCallingScreen()](#module_PhoneContainer--module.exports+setCallingScreen)
            * [.setHomeSection()](#module_PhoneContainer--module.exports+setHomeSection)
            * [.setHistorySection()](#module_PhoneContainer--module.exports+setHistorySection)
            * [.setContactInfoSection()](#module_PhoneContainer--module.exports+setContactInfoSection)
            * [.setDialPadSection()](#module_PhoneContainer--module.exports+setDialPadSection)
            * [.handleToggleAddToCampaign()](#module_PhoneContainer--module.exports+handleToggleAddToCampaign)
            * [.displayAppSettings()](#module_PhoneContainer--module.exports+displayAppSettings)
            * [.hideAppSettings()](#module_PhoneContainer--module.exports+hideAppSettings)
            * [.handleChangeInputEventSearchBar(event)](#module_PhoneContainer--module.exports+handleChangeInputEventSearchBar)
            * [.handleChangeInputEventDialPad(event)](#module_PhoneContainer--module.exports+handleChangeInputEventDialPad)
            * [.sanitizeNumber(number)](#module_PhoneContainer--module.exports+sanitizeNumber) -- <code>string</code>
            * [.isNumberValid(number)](#module_PhoneContainer--module.exports+isNumberValid) -- <code>boolean</code>
            * [.handleUpdateResultsEvent(event)](#module_PhoneContainer--module.exports+handleUpdateResultsEvent)
            * [.handleContactPicked(event)](#module_PhoneContainer--module.exports+handleContactPicked)
            * [.handleSingleContactEvent()](#module_PhoneContainer--module.exports+handleSingleContactEvent)
            * [.handleTextMessageEvent(event)](#module_PhoneContainer--module.exports+handleTextMessageEvent)
            * [.handleHistoryCallEvent(event)](#module_PhoneContainer--module.exports+handleHistoryCallEvent)
            * [.handleUpcomingCallEvent(event)](#module_PhoneContainer--module.exports+handleUpcomingCallEvent)
            * [.handleSearchbarCallEvent()](#module_PhoneContainer--module.exports+handleSearchbarCallEvent)
            * [.handleRequestStatusChangeEvent(event)](#module_PhoneContainer--module.exports+handleRequestStatusChangeEvent)
            * [.handleClickToCallEvent(message)](#module_PhoneContainer--module.exports+handleClickToCallEvent)
            * [.updateAgentStatus(newStatus)](#module_PhoneContainer--module.exports+updateAgentStatus)
            * [.handleCallCampaignEvent(event)](#module_PhoneContainer--module.exports+handleCallCampaignEvent)
            * [.handleCallNextEvent()](#module_PhoneContainer--module.exports+handleCallNextEvent)
            * [.handleTextCampaignEvent(event)](#module_PhoneContainer--module.exports+handleTextCampaignEvent)
            * [.handleCampaignSelectedEvent(event)](#module_PhoneContainer--module.exports+handleCampaignSelectedEvent)
            * [.fetchQuickCampaignById(quickCampaignId)](#module_PhoneContainer--module.exports+fetchQuickCampaignById)
            * [.handleNavigateToNextEvent()](#module_PhoneContainer--module.exports+handleNavigateToNextEvent)
            * [.handleDispatchNavigateToNextEvent()](#module_PhoneContainer--module.exports+handleDispatchNavigateToNextEvent)
            * [.handleAssignDataToCallingPerson(personData)](#module_PhoneContainer--module.exports+handleAssignDataToCallingPerson)
            * [.handleCallRequestEvent()](#module_PhoneContainer--module.exports+handleCallRequestEvent)
            * [.handleSettingsChanged(event)](#module_PhoneContainer--module.exports+handleSettingsChanged)
            * [.handleUpdateDevicesSettings(event)](#module_PhoneContainer--module.exports+handleUpdateDevicesSettings) -- <code>void</code>
            * [.handleSendDTMFEvent(event)](#module_PhoneContainer--module.exports+handleSendDTMFEvent)
            * [.handleHoldCallEvent()](#module_PhoneContainer--module.exports+handleHoldCallEvent)
            * [.handleUnholdCallEvent()](#module_PhoneContainer--module.exports+handleUnholdCallEvent)
            * [.handleMuteCallEvent()](#module_PhoneContainer--module.exports+handleMuteCallEvent)
            * [.handleUnmuteCallEvent()](#module_PhoneContainer--module.exports+handleUnmuteCallEvent)
            * [.handleTerminateCallEvent()](#module_PhoneContainer--module.exports+handleTerminateCallEvent)
            * [.handleNewSessionEvent(event)](#module_PhoneContainer--module.exports+handleNewSessionEvent) -- <code>void</code>
            * [.handleSessionStateEvent(event)](#module_PhoneContainer--module.exports+handleSessionStateEvent)
            * [.handleCallAccepted()](#module_PhoneContainer--module.exports+handleCallAccepted)
            * [.handleInvokeTimerMethod(status)](#module_PhoneContainer--module.exports+handleInvokeTimerMethod)
            * [.handleUpdateCampaignItemEvent(event)](#module_PhoneContainer--module.exports+handleUpdateCampaignItemEvent)
            * [.handleUpdateCampaign(status, endInteraction)](#module_PhoneContainer--module.exports+handleUpdateCampaign)
            * [.handleTaskCompleted()](#module_PhoneContainer--module.exports+handleTaskCompleted)
            * [.handleCallEnded()](#module_PhoneContainer--module.exports+handleCallEnded)
            * [.handleCallConfirmed()](#module_PhoneContainer--module.exports+handleCallConfirmed)
            * [.handleCallFailed()](#module_PhoneContainer--module.exports+handleCallFailed)
            * [.handleCallInProgress()](#module_PhoneContainer--module.exports+handleCallInProgress)
            * [.handleSendShowQuakkerUtilityEvent()](#module_PhoneContainer--module.exports+handleSendShowQuakkerUtilityEvent)
            * [.clearData()](#module_PhoneContainer--module.exports+clearData)
            * [.prepareDataForCallNext()](#module_PhoneContainer--module.exports+prepareDataForCallNext)
            * [.handleRejectCallEvent()](#module_PhoneContainer--module.exports+handleRejectCallEvent)
            * [.handleAcceptCallEvent()](#module_PhoneContainer--module.exports+handleAcceptCallEvent)
            * [.handleClosePhoneCallScreenEvent()](#module_PhoneContainer--module.exports+handleClosePhoneCallScreenEvent)
            * [.handleShowHomePanelEvent()](#module_PhoneContainer--module.exports+handleShowHomePanelEvent)
            * [.handleShowCampaignScreenEvent()](#module_PhoneContainer--module.exports+handleShowCampaignScreenEvent)
            * [.handleExitCampaignScreenEvent()](#module_PhoneContainer--module.exports+handleExitCampaignScreenEvent)
            * [.handleItemSelected(event)](#module_PhoneContainer--module.exports+handleItemSelected)
            * [.handleShowHistoryPanelEvent()](#module_PhoneContainer--module.exports+handleShowHistoryPanelEvent)
            * [.handleCallEventCreated()](#module_PhoneContainer--module.exports+handleCallEventCreated)
            * [.handleLogout()](#module_PhoneContainer--module.exports+handleLogout)
            * [.updateHistoryCounter(counter)](#module_PhoneContainer--module.exports+updateHistoryCounter)
            * [.handleRefreshHistoryList()](#module_PhoneContainer--module.exports+handleRefreshHistoryList)
            * [.playRingtone()](#module_PhoneContainer--module.exports+playRingtone)
            * [.stopRingtone()](#module_PhoneContainer--module.exports+stopRingtone)
            * [.prepareStartAnimation(event)](#module_PhoneContainer--module.exports+prepareStartAnimation)
            * [.prepareStopAnimation(event)](#module_PhoneContainer--module.exports+prepareStopAnimation)
            * [.handleMinimize()](#module_PhoneContainer--module.exports+handleMinimize)
        * _inner_
            * [~subscribeToPlatformEvent()](#module_PhoneContainer--module.exports..subscribeToPlatformEvent)
            * [~unsubscribeFromPlatformEvent()](#module_PhoneContainer--module.exports..unsubscribeFromPlatformEvent)
            * [~handleAddPersonToCampaign(event)](#module_PhoneContainer--module.exports..handleAddPersonToCampaign)

<a name="exp_module_PhoneContainer--module.exports"></a>

### module.exports ÔçÉ <code>NavigationMixin</code> --
**Kind**: Exported class  
**Extends**: <code>NavigationMixin</code>  
<a name="new_module_PhoneContainer--module.exports_new"></a>

#### new module.exports()
A class for managing phone interactions, controlling UI based on call state,
             and handling user interactions like dialing, accepting, or ending a call.
             It also manages the call history and missed calls.

<a name="module_PhoneContainer--module.exports+labels"></a>

#### module.exports.labels
A proxy object for the `labelsList` which returns 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Properties**

| Type |
| --- |
| <code>Proxy</code> | 

<a name="module_PhoneContainer--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+userData"></a>

#### module.exports.userData() -- <code>Object</code>
Getter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>Object</code> - The current user data.  
<a name="module_PhoneContainer--module.exports+userData"></a>

#### module.exports.userData(value)
Setter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="module_PhoneContainer--module.exports+appSettings"></a>

#### module.exports.appSettings() -- <code>Object</code>
Getter for the application settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>Object</code> - The current application settings.  
<a name="module_PhoneContainer--module.exports+appSettings"></a>

#### module.exports.appSettings(value)
Setter for the application settings, updates call results based on the new settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new application settings. |

<a name="module_PhoneContainer--module.exports+isAdmin"></a>

#### module.exports.isAdmin() -- <code>Boolean</code>
Getter for the admin status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>Boolean</code> - True if the user is an admin, false otherwise.  
<a name="module_PhoneContainer--module.exports+isAdmin"></a>

#### module.exports.isAdmin(value)
Setter for the admin status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The new admin status. |

<a name="module_PhoneContainer--module.exports+devices"></a>

#### module.exports.devices() -- <code>Object</code>
Getter for the devices.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>Object</code> - The current devices.  
<a name="module_PhoneContainer--module.exports+devices"></a>

#### module.exports.devices(value)
Setter for the devices.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new devices. |

<a name="module_PhoneContainer--module.exports+defaultDevices"></a>

#### module.exports.defaultDevices() -- <code>Object</code>
Getter for the default devices.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>Object</code> - The default devices.  
<a name="module_PhoneContainer--module.exports+defaultDevices"></a>

#### module.exports.defaultDevices(value)
Setter for the default devices.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new default devices. |

<a name="module_PhoneContainer--module.exports+handleFetchNewCampaignData"></a>

#### module.exports.handleFetchNewCampaignData(message)
Handles new data received for a campaign from a platform event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>Object</code> | The message payload from the platform event. |

<a name="module_PhoneContainer--module.exports+handleUpdateAgentNumber"></a>

#### module.exports.handleUpdateAgentNumber(event)
Dispatches an event to update agent number settings based on user interaction.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the updated agent number settings. |

<a name="module_PhoneContainer--module.exports+handleUpdateCampaignJSON"></a>

#### module.exports.handleUpdateCampaignJSON(newCampaignJSON)
Updates the campaign JSON with new data fetched from the server.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| newCampaignJSON | <code>Object</code> | The new campaign data to be used. |

<a name="module_PhoneContainer--module.exports+agentStatus"></a>

#### module.exports.agentStatus() -- <code>string</code>
Getter for the agentStatus value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>string</code> - The current agentStatus value.  
**Api**:   
<a name="module_PhoneContainer--module.exports+agentStatus"></a>

#### module.exports.agentStatus(value)
Setter for the agentStatus value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | The new agentStatus value. |

<a name="module_PhoneContainer--module.exports+handleChildCmpConnected"></a>

#### module.exports.handleChildCmpConnected(event)
Handles the connection of child components, associating the event target with a property.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleChildCmpDisconnected"></a>

#### module.exports.handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+getCallingPersonId"></a>

#### module.exports.getCallingPersonId() -- <code>string</code>
Retrieves the ID of the calling person if available.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>string</code> - - The ID of the calling person or null if not available.  
<a name="module_PhoneContainer--module.exports+wiredFieldLabels"></a>

#### module.exports.wiredFieldLabels()
Wired method to fetch field labels.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
|  | <code>Object</code> | Destructured object containing error and data properties. |

<a name="module_PhoneContainer--module.exports+wiredcallHistory"></a>

#### module.exports.wiredcallHistory(result)
Wired method to fetch call history.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| result | <code>Object</code> | The result object containing data and error properties. |

<a name="module_PhoneContainer--module.exports+handleUpdateOffsetEvent"></a>

#### module.exports.handleUpdateOffsetEvent()
Handler for updating the offset for paginated call history fetching.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+updateMissedCallsCounter"></a>

#### module.exports.updateMissedCallsCounter()
Updates the missed calls counter from local storage.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleCallingPersonUpdateEvent"></a>

#### module.exports.handleCallingPersonUpdateEvent(event)
Handler for updating the calling person information upon receiving an event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleUpdateCallingPerson"></a>

#### module.exports.handleUpdateCallingPerson(event)
Updates the calling person information.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+navigateToRecordDetail"></a>

#### module.exports.navigateToRecordDetail()
Navigates to the record detail page of the calling person.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleChangeScreen"></a>

#### module.exports.handleChangeScreen(screen)
Changes the screen view based on the screen type provided.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| screen | <code>string</code> | The screen type. |

<a name="module_PhoneContainer--module.exports+handleChangeSection"></a>

#### module.exports.handleChangeSection(section)
Changes the section view based on the section type provided.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| section | <code>string</code> | The section type. |

<a name="module_PhoneContainer--module.exports+setHomeScreen"></a>

#### module.exports.setHomeScreen()
Sets the view to the home screen and changes the section to the home section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+setPhoneCallScreen"></a>

#### module.exports.setPhoneCallScreen()
Sets the view to the phone call screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+setCallingScreen"></a>

#### module.exports.setCallingScreen()
Sets the view to the calling screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+setHomeSection"></a>

#### module.exports.setHomeSection()
Sets the view to the home section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+setHistorySection"></a>

#### module.exports.setHistorySection()
Sets the view to the history section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+setContactInfoSection"></a>

#### module.exports.setContactInfoSection()
Sets the view to the contact info section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+setDialPadSection"></a>

#### module.exports.setDialPadSection()
Toggles the view of the dial pad section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleToggleAddToCampaign"></a>

#### module.exports.handleToggleAddToCampaign()
Toggles the view of the dial pad section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+displayAppSettings"></a>

#### module.exports.displayAppSettings()
Displays the application settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+hideAppSettings"></a>

#### module.exports.hideAppSettings()
Hides the application settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleChangeInputEventSearchBar"></a>

#### module.exports.handleChangeInputEventSearchBar(event)
Handles the change of input from search bar, updating the input value,
             and determining whether to enable the call button and show results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleChangeInputEventDialPad"></a>

#### module.exports.handleChangeInputEventDialPad(event)
Handles the change of input from dial pad, updating the input value,
             and determining whether to enable the call button and show results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+sanitizeNumber"></a>

#### module.exports.sanitizeNumber(number) -- <code>string</code>
Removes all whitespace, hyphens, and parentheses from a phone number.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>string</code> - - The sanitized phone number.  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>string</code> | The phone number to sanitize. |

<a name="module_PhoneContainer--module.exports+isNumberValid"></a>

#### module.exports.isNumberValid(number) -- <code>boolean</code>
Validates a phone number against a specific pattern, ignoring whitespace and hyphens.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Returns**: <code>boolean</code> - - Whether the phone number is valid.  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>string</code> | The phone number to validate. |

<a name="module_PhoneContainer--module.exports+handleUpdateResultsEvent"></a>

#### module.exports.handleUpdateResultsEvent(event)
Handles the update of search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleContactPicked"></a>

#### module.exports.handleContactPicked(event)
Handles the selection of a contact, updating the calling person and navigating to the record detail.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleSingleContactEvent"></a>

#### module.exports.handleSingleContactEvent()
Handles the event of a single contact, triggering a call request event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleTextMessageEvent"></a>

#### module.exports.handleTextMessageEvent(event)
Handles the event of a message being sent, updating the calling person and triggering a call request event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleHistoryCallEvent"></a>

#### module.exports.handleHistoryCallEvent(event)
Handles the event of a history call, updating the calling person and triggering a call request event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleUpcomingCallEvent"></a>

#### module.exports.handleUpcomingCallEvent(event)
Handles an upcoming call event, setting up the calling person, phone number, and new task details.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing call details. |

<a name="module_PhoneContainer--module.exports+handleSearchbarCallEvent"></a>

#### module.exports.handleSearchbarCallEvent()
Handles a call event triggered from the search bar, setting up the phone number and calling person, and initiating the call request.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleRequestStatusChangeEvent"></a>

#### module.exports.handleRequestStatusChangeEvent(event)
Dispatches an agent status change event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the new status. |

<a name="module_PhoneContainer--module.exports+handleClickToCallEvent"></a>

#### module.exports.handleClickToCallEvent(message)
Handles a click to call event, looking up the record by ID and updating the calling person and phone number.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| message | <code>object</code> | The message object containing the record ID. |

<a name="module_PhoneContainer--module.exports+updateAgentStatus"></a>

#### module.exports.updateAgentStatus(newStatus)
Updates the agent status and propagates the change to the child component.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| newStatus | <code>string</code> | The new status of the agent. |

<a name="module_PhoneContainer--module.exports+handleCallCampaignEvent"></a>

#### module.exports.handleCallCampaignEvent(event)
Handles the event for initiating a call within a campaign.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing campaign details. |

<a name="module_PhoneContainer--module.exports+handleCallNextEvent"></a>

#### module.exports.handleCallNextEvent()
Handles the event for initiating a call within a campaign.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleTextCampaignEvent"></a>

#### module.exports.handleTextCampaignEvent(event)
Handles the event for initiating a call within a campaign.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing campaign details. |

<a name="module_PhoneContainer--module.exports+handleCampaignSelectedEvent"></a>

#### module.exports.handleCampaignSelectedEvent(event)
Handles the event when a campaign is selected by the user.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the selected campaign details. |

<a name="module_PhoneContainer--module.exports+fetchQuickCampaignById"></a>

#### module.exports.fetchQuickCampaignById(quickCampaignId)
Fetches a quick campaign by its ID from the server.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| quickCampaignId | <code>String</code> | The ID of the quick campaign to fetch. |

<a name="module_PhoneContainer--module.exports+handleNavigateToNextEvent"></a>

#### module.exports.handleNavigateToNextEvent()
Handles the event navigate to next contact in the campaign list.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleDispatchNavigateToNextEvent"></a>

#### module.exports.handleDispatchNavigateToNextEvent()
Prepares the data for the next call in the campaign.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleAssignDataToCallingPerson"></a>

#### module.exports.handleAssignDataToCallingPerson(personData)
Assigns fetched data to the calling person object in the component state.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| personData | <code>Object</code> | The data of the person to be assigned. |

<a name="module_PhoneContainer--module.exports+handleCallRequestEvent"></a>

#### module.exports.handleCallRequestEvent()
Initiates a call request if the phone number is valid, or shows a toast message if it's not.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleSettingsChanged"></a>

#### module.exports.handleSettingsChanged(event)
Dispatches a settings changed event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the updated settings. |

<a name="module_PhoneContainer--module.exports+handleUpdateDevicesSettings"></a>

#### module.exports.handleUpdateDevicesSettings(event) -- <code>void</code>
Handles the event for updating the devices settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the updated devices settings. |

<a name="module_PhoneContainer--module.exports+handleSendDTMFEvent"></a>

#### module.exports.handleSendDTMFEvent(event)
Dispatches a 'dtmf' custom event with the provided detail.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the DTMF (Dual-Tone Multi-Frequency) signal data. |

<a name="module_PhoneContainer--module.exports+handleHoldCallEvent"></a>

#### module.exports.handleHoldCallEvent()
Dispatches a 'holdcall' custom event indicating a request to hold the current call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleUnholdCallEvent"></a>

#### module.exports.handleUnholdCallEvent()
Dispatches an 'unholdcall' custom event indicating a request to unhold the current call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleMuteCallEvent"></a>

#### module.exports.handleMuteCallEvent()
Dispatches a 'mutecall' custom event indicating a request to mute the current call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleUnmuteCallEvent"></a>

#### module.exports.handleUnmuteCallEvent()
Dispatches an 'unmutecall' custom event indicating a request to unmute the current call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleTerminateCallEvent"></a>

#### module.exports.handleTerminateCallEvent()
Dispatches a terminate call event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleNewSessionEvent"></a>

#### module.exports.handleNewSessionEvent(event) -- <code>void</code>
Handles the event for starting the new session event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the session details. |

<a name="module_PhoneContainer--module.exports+handleSessionStateEvent"></a>

#### module.exports.handleSessionStateEvent(event)
Handles a session state event, updating the phone number, unique call ID, and handling the call state accordingly.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the session state, phone number, and unique call ID. |

<a name="module_PhoneContainer--module.exports+handleCallAccepted"></a>

#### module.exports.handleCallAccepted()
Handles a call accepted state, stopping the ringtone if the call was not initiated, changing the screen to the phone call screen, and marking the task as completed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleInvokeTimerMethod"></a>

#### module.exports.handleInvokeTimerMethod(status)
Invokes a method related to the call timer on the child component.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>String</code> | The status to pass to the timer method. |

<a name="module_PhoneContainer--module.exports+handleUpdateCampaignItemEvent"></a>

#### module.exports.handleUpdateCampaignItemEvent(event)
Handles the event for updating a specific item within a campaign.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing details for the update. |

<a name="module_PhoneContainer--module.exports+handleUpdateCampaign"></a>

#### module.exports.handleUpdateCampaign(status, endInteraction)
Updates the campaign status based on interactions or decisions made during a call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>String</code> | The new status to apply to the campaign or campaign item. |
| endInteraction | <code>Boolean</code> | Indicates whether the interaction with the current campaign item has ended. |

<a name="module_PhoneContainer--module.exports+handleTaskCompleted"></a>

#### module.exports.handleTaskCompleted()
Marks the task as completed asynchronously, and refreshes the detail page if the update is successful.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleCallEnded"></a>

#### module.exports.handleCallEnded()
Handles a call ended state, terminating the call on the phone call screen, and showing a toast message to notify the user.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleCallConfirmed"></a>

#### module.exports.handleCallConfirmed()
Handles a call confirmed state, changing the screen to the phone call screen, and showing a toast message to notify the user.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleCallFailed"></a>

#### module.exports.handleCallFailed()
Handles a failed call event by stopping the ringtone (if not initiated by the user), clearing data, and redirecting the user to the home screen with a toast message.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleCallInProgress"></a>

#### module.exports.handleCallInProgress()
Handles a call in progress event by playing the ringtone (if not initiated by the user), changing the screen to the calling screen, and displaying a toast message.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleSendShowQuakkerUtilityEvent"></a>

#### module.exports.handleSendShowQuakkerUtilityEvent()
Handles the event for showing the Quakker utility.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+clearData"></a>

#### module.exports.clearData()
Clears the current data related to the call, search results, and input fields.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+prepareDataForCallNext"></a>

#### module.exports.prepareDataForCallNext()
Prepares the component state for the next call within a campaign by resetting relevant data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleRejectCallEvent"></a>

#### module.exports.handleRejectCallEvent()
Dispatches a custom event to reject the call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleAcceptCallEvent"></a>

#### module.exports.handleAcceptCallEvent()
Dispatches a custom event to accept the call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleClosePhoneCallScreenEvent"></a>

#### module.exports.handleClosePhoneCallScreenEvent()
Clears data, refreshes the task list on the home screen, updates agent status and navigates the user back to the home screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleShowHomePanelEvent"></a>

#### module.exports.handleShowHomePanelEvent()
Clears data and navigates the user to the home section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleShowCampaignScreenEvent"></a>

#### module.exports.handleShowCampaignScreenEvent()
Handles the event to show the campaign screen.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleExitCampaignScreenEvent"></a>

#### module.exports.handleExitCampaignScreenEvent()
Handles the event to exit the campaign screen and return to the previous state.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleItemSelected"></a>

#### module.exports.handleItemSelected(event)
Handles selection events in the UI, such as selecting tasks or campaigns from a menu.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing details of the item selected. |

<a name="module_PhoneContainer--module.exports+handleShowHistoryPanelEvent"></a>

#### module.exports.handleShowHistoryPanelEvent()
Clears data and navigates the user to the history section, updating the missed calls counter if necessary.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleCallEventCreated"></a>

#### module.exports.handleCallEventCreated()
Handles the event when a call is created by refreshing the history list.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+handleLogout"></a>

#### module.exports.handleLogout()
Dispatches a custom event to logout.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+updateHistoryCounter"></a>

#### module.exports.updateHistoryCounter(counter)
Updates the history counter with the number of new missed calls.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| counter | <code>number</code> | The number of new missed calls. |

<a name="module_PhoneContainer--module.exports+handleRefreshHistoryList"></a>

#### module.exports.handleRefreshHistoryList()
Refreshes the call history list and updates the missed calls counter asynchronously if the call history data has changed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
**Api**:   
<a name="module_PhoneContainer--module.exports+playRingtone"></a>

#### module.exports.playRingtone()
Initiates the ringtone play and updates the document title with the incoming call information.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+stopRingtone"></a>

#### module.exports.stopRingtone()
Stops the ringtone play and restores the document title.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports+prepareStartAnimation"></a>

#### module.exports.prepareStartAnimation(event)
Prepares the start of an animation on a specified element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+prepareStopAnimation"></a>

#### module.exports.prepareStopAnimation(event)
Prepares the stop of an animation on a specified element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="module_PhoneContainer--module.exports+handleMinimize"></a>

#### module.exports.handleMinimize()
Handles the minimize button click event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports..subscribeToPlatformEvent"></a>

#### module.exports~subscribeToPlatformEvent()
Subscribes to a platform event channel to listen for events.

**Kind**: inner method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports..unsubscribeFromPlatformEvent"></a>

#### module.exports~unsubscribeFromPlatformEvent()
Unsubscribes from the platform event channel to stop listening for events.

**Kind**: inner method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  
<a name="module_PhoneContainer--module.exports..handleAddPersonToCampaign"></a>

#### module.exports~handleAddPersonToCampaign(event)
Initiates the process of adding a person to a campaign by toggling the UI component and setting the person data.

**Kind**: inner method of [<code>module.exports</code>](#exp_module_PhoneContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | Contains details of the person to be added to the campaign. |

<a name="module_quakkerWelcomeScreen"></a>

## quakkerWelcomeScreen
This module defines a Lightning Web Component (LWC) that serves as a welcome screen for the Quakker application.

**Requires**: <code>module:api</code>, <code>module:LightningElement</code>, <code>module:wire</code>, <code>module:quakkerLogoWelcome</code>, <code>module:loadStyle</code>, <code>module:Styles</code>, <code>module:toastStyling</code>, <code>module:communicationUtils</code>, <code>module:MessageContext</code>, <code>module:labelsList</code>  

* [quakkerWelcomeScreen](#module_quakkerWelcomeScreen)
    * [module.exports](#exp_module_quakkerWelcomeScreen--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_quakkerWelcomeScreen--module.exports_new)
        * [.labels](#module_quakkerWelcomeScreen--module.exports+labels)
        * [.connectedCallback()](#module_quakkerWelcomeScreen--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_quakkerWelcomeScreen--module.exports+disconnectedCallback)
        * [.sendHideSpinnerMessage()](#module_quakkerWelcomeScreen--module.exports+sendHideSpinnerMessage)
        * [.userData()](#module_quakkerWelcomeScreen--module.exports+userData) -- <code>Object</code>
        * [.userData(value)](#module_quakkerWelcomeScreen--module.exports+userData)
        * [.handleCredentialsProvided(event)](#module_quakkerWelcomeScreen--module.exports+handleCredentialsProvided)
        * [.handleCreateTrialAccount()](#module_quakkerWelcomeScreen--module.exports+handleCreateTrialAccount)
        * [.handleStandardPanel()](#module_quakkerWelcomeScreen--module.exports+handleStandardPanel)
        * [.handleBackToOptions()](#module_quakkerWelcomeScreen--module.exports+handleBackToOptions)
        * [.showWelcomeOptions()](#module_quakkerWelcomeScreen--module.exports+showWelcomeOptions) -- <code>Boolean</code>
        * [.showStandardLogin()](#module_quakkerWelcomeScreen--module.exports+showStandardLogin) -- <code>Boolean</code>
        * [.showTrialForm()](#module_quakkerWelcomeScreen--module.exports+showTrialForm) -- <code>Boolean</code>

<a name="exp_module_quakkerWelcomeScreen--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_quakkerWelcomeScreen--module.exports_new"></a>

#### new module.exports()
A Lightning Web Component that displays a welcome screen for Quakker.
             It handles user interactions for navigating between different modes (welcome, trial, standard).

<a name="module_quakkerWelcomeScreen--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that is invoked when the component is inserted into the DOM.
             It sets the initial display mode and loads necessary styles.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
Lifecycle hook that is invoked when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+sendHideSpinnerMessage"></a>

#### module.exports.sendHideSpinnerMessage()
Sends a message to hide the spinner.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+userData"></a>

#### module.exports.userData() -- <code>Object</code>
Getter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
**Returns**: <code>Object</code> - The current user data.  
<a name="module_quakkerWelcomeScreen--module.exports+userData"></a>

#### module.exports.userData(value)
Setter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="module_quakkerWelcomeScreen--module.exports+handleCredentialsProvided"></a>

#### module.exports.handleCredentialsProvided(event)
Handles the event when credentials are provided.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the provided credentials. |

<a name="module_quakkerWelcomeScreen--module.exports+handleCreateTrialAccount"></a>

#### module.exports.handleCreateTrialAccount()
Handles the action to create a trial account.
             It changes the display mode to 'trial' and hides the welcome logo.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+handleStandardPanel"></a>

#### module.exports.handleStandardPanel()
Handles the action to show the standard login panel.
             It changes the display mode to 'standard' and hides the welcome logo.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+handleBackToOptions"></a>

#### module.exports.handleBackToOptions()
Handles the action to go back to the welcome options.
             It changes the display mode to 'welcome' and shows the welcome logo.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
<a name="module_quakkerWelcomeScreen--module.exports+showWelcomeOptions"></a>

#### module.exports.showWelcomeOptions() -- <code>Boolean</code>
Getter that determines if the welcome options should be displayed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
**Returns**: <code>Boolean</code> - True if the display mode is 'welcome', false otherwise.  
<a name="module_quakkerWelcomeScreen--module.exports+showStandardLogin"></a>

#### module.exports.showStandardLogin() -- <code>Boolean</code>
Getter that determines if the standard login panel should be displayed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
**Returns**: <code>Boolean</code> - True if the display mode is 'standard', false otherwise.  
<a name="module_quakkerWelcomeScreen--module.exports+showTrialForm"></a>

#### module.exports.showTrialForm() -- <code>Boolean</code>
Getter that determines if the trial form should be displayed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_quakkerWelcomeScreen--module.exports)  
**Returns**: <code>Boolean</code> - True if the display mode is 'trial', false otherwise.  
<a name="module_SearchBar"></a>

## SearchBar
This module defines a Lightning Web Component for handling search bar interactions.

**Requires**: <code>module:lwc</code>, <code>module:c/customLabelsUtils</code>, <code>module:@salesforce/resourceUrl/erease\_icon</code>, <code>module:@salesforce/resourceUrl/search\_icon</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [SearchBar](#module_SearchBar)
    * [module.exports](#exp_module_SearchBar--module.exports) --
        * [new module.exports()](#new_module_SearchBar--module.exports_new)
        * [.searchValue](#module_SearchBar--module.exports+searchValue) -- <code>string</code>
        * [.searchValue](#module_SearchBar--module.exports+searchValue)
        * [.labels](#module_SearchBar--module.exports+labels)
        * [.connectedCallback()](#module_SearchBar--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_SearchBar--module.exports+disconnectedCallback)
        * [.handleChangeInput(event)](#module_SearchBar--module.exports+handleChangeInput)
        * [.handleKeyUp(event)](#module_SearchBar--module.exports+handleKeyUp)
        * [.handleEraseInput()](#module_SearchBar--module.exports+handleEraseInput)
        * [.focusOnInput()](#module_SearchBar--module.exports+focusOnInput)
        * [.handleChangeInputEvent()](#module_SearchBar--module.exports+handleChangeInputEvent)
        * [.handleCallRequestEvent()](#module_SearchBar--module.exports+handleCallRequestEvent)
        * [.prepareStartAnimation(event)](#module_SearchBar--module.exports+prepareStartAnimation)
        * [.prepareStopAnimation(event)](#module_SearchBar--module.exports+prepareStopAnimation)

<a name="exp_module_SearchBar--module.exports"></a>

### module.exports --
**Kind**: Exported class  
<a name="new_module_SearchBar--module.exports_new"></a>

#### new module.exports()
A class for managing search bar interactions, such as typing in search value,
             triggering search when pressing the enter key, and erasing input value.

<a name="module_SearchBar--module.exports+searchValue"></a>

#### module.exports.searchValue -- <code>string</code>
Returns the current value of the search input.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
**Returns**: <code>string</code> - The current value of the search input field.  
**Getter**:   
<a name="module_SearchBar--module.exports+searchValue"></a>

#### module.exports.searchValue
Sets the value of the search input and triggers the input change event handler.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | The new value to set for the search input field. |

<a name="module_SearchBar--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+handleChangeInput"></a>

#### module.exports.handleChangeInput(event)
Handles changes in the input field and dispatches a corresponding event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The change event from the input field. |

<a name="module_SearchBar--module.exports+handleKeyUp"></a>

#### module.exports.handleKeyUp(event)
Handles key up event, triggering a call request event when enter key is pressed.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The key up event from the input field. |

<a name="module_SearchBar--module.exports+handleEraseInput"></a>

#### module.exports.handleEraseInput()
Erases the last character from the search input and sets focus on the input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+focusOnInput"></a>

#### module.exports.focusOnInput()
Sets focus on the search input field.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+handleChangeInputEvent"></a>

#### module.exports.handleChangeInputEvent()
Dispatches a change input event with the current search value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+handleCallRequestEvent"></a>

#### module.exports.handleCallRequestEvent()
Dispatches a call request event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  
<a name="module_SearchBar--module.exports+prepareStartAnimation"></a>

#### module.exports.prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="module_SearchBar--module.exports+prepareStopAnimation"></a>

#### module.exports.prepareStopAnimation(event)
Stops the animation on the given element.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchBar--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to stop animating. |

<a name="module_SearchContainer"></a>

## SearchContainer
This module defines a Lightning Web Component for managing search functionality within a container.

**Requires**: <code>module:lwc</code>, <code>module:c/utils</code>, <code>module:@salesforce/apex/PhoneAppController.handleSearchPhoneNumber</code>, <code>module:c/customLabelsUtils</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:@salesforce/resourceUrl/Styles</code>  

* [SearchContainer](#module_SearchContainer)
    * [module.exports](#exp_module_SearchContainer--module.exports) --
        * [new module.exports()](#new_module_SearchContainer--module.exports_new)
        * _instance_
            * [.contact](#module_SearchContainer--module.exports+contact)
            * [.contact](#module_SearchContainer--module.exports+contact)
            * [.isSingleContact](#module_SearchContainer--module.exports+isSingleContact)
            * [.isSingleContact](#module_SearchContainer--module.exports+isSingleContact)
            * [.callInitiated](#module_SearchContainer--module.exports+callInitiated)
            * [.callInitiated](#module_SearchContainer--module.exports+callInitiated)
            * [.callInProgress](#module_SearchContainer--module.exports+callInProgress)
            * [.callInProgress](#module_SearchContainer--module.exports+callInProgress)
            * [.labels](#module_SearchContainer--module.exports+labels)
            * [.connectedCallback()](#module_SearchContainer--module.exports+connectedCallback)
            * [.disconnectedCallback()](#module_SearchContainer--module.exports+disconnectedCallback)
            * [.inputValue()](#module_SearchContainer--module.exports+inputValue) -- <code>string</code>
            * [.inputValue(value)](#module_SearchContainer--module.exports+inputValue)
            * [.updateContact(record)](#module_SearchContainer--module.exports+updateContact)
            * [.renderedCallback()](#module_SearchContainer--module.exports+renderedCallback)
            * [.handleContactPickedEvent()](#module_SearchContainer--module.exports+handleContactPickedEvent)
            * [.handleContactClicked(event)](#module_SearchContainer--module.exports+handleContactClicked)
            * [.handleUpdateResultsEvent(event)](#module_SearchContainer--module.exports+handleUpdateResultsEvent)
            * [.handleCallRequestFromResults(event)](#module_SearchContainer--module.exports+handleCallRequestFromResults)
            * [.handleTextMessageEvent(event)](#module_SearchContainer--module.exports+handleTextMessageEvent)
            * [.handleContactAssign(event)](#module_SearchContainer--module.exports+handleContactAssign)
            * [.handleCallRequest()](#module_SearchContainer--module.exports+handleCallRequest)
            * [.handleBackToResults()](#module_SearchContainer--module.exports+handleBackToResults)
            * [.handleClearContactData()](#module_SearchContainer--module.exports+handleClearContactData)
            * [.handleResetBeforeSearch()](#module_SearchContainer--module.exports+handleResetBeforeSearch)
            * [.handleSearch()](#module_SearchContainer--module.exports+handleSearch)
            * [.search(searchKey)](#module_SearchContainer--module.exports+search)
            * [.handleLoadMoreResults(event)](#module_SearchContainer--module.exports+handleLoadMoreResults)
            * [.handleChangeSection(section)](#module_SearchContainer--module.exports+handleChangeSection)
            * [.setContactSection()](#module_SearchContainer--module.exports+setContactSection)
            * [.setResultsSection()](#module_SearchContainer--module.exports+setResultsSection)
            * [.setNodataSection()](#module_SearchContainer--module.exports+setNodataSection)
            * [.setDefaultSection()](#module_SearchContainer--module.exports+setDefaultSection)
        * _inner_
            * [~handleAddPersonToCampaign(event)](#module_SearchContainer--module.exports..handleAddPersonToCampaign)

<a name="exp_module_SearchContainer--module.exports"></a>

### module.exports --
**Kind**: Exported class  
<a name="new_module_SearchContainer--module.exports_new"></a>

#### new module.exports()
A class for managing search functionality, handling search results,
             displaying specific sections based on data and user interactions.

<a name="module_SearchContainer--module.exports+contact"></a>

#### module.exports.contact
Gets the contact information.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Getter**:   
<a name="module_SearchContainer--module.exports+contact"></a>

#### module.exports.contact
Sets the contact information

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The contact information. |

<a name="module_SearchContainer--module.exports+isSingleContact"></a>

#### module.exports.isSingleContact
Determines if only one contact is being displayed

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Getter**:   
<a name="module_SearchContainer--module.exports+isSingleContact"></a>

#### module.exports.isSingleContact
Sets whether only one contact is being displayed

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The single contact flag |

<a name="module_SearchContainer--module.exports+callInitiated"></a>

#### module.exports.callInitiated
Determines if a call has been initiated

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Getter**:   
<a name="module_SearchContainer--module.exports+callInitiated"></a>

#### module.exports.callInitiated
Sets whether a call has been initiated

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The call initiated flag |

<a name="module_SearchContainer--module.exports+callInProgress"></a>

#### module.exports.callInProgress
Determines if a call is currently in progress

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Getter**:   
<a name="module_SearchContainer--module.exports+callInProgress"></a>

#### module.exports.callInProgress
Sets whether a call is currently in progress

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The call in progress flag |

<a name="module_SearchContainer--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+inputValue"></a>

#### module.exports.inputValue() -- <code>string</code>
Getter for the input value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Returns**: <code>string</code> - The current input value.  
**Api**:   
<a name="module_SearchContainer--module.exports+inputValue"></a>

#### module.exports.inputValue(value)
Setter for the input value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | The new input value. |

<a name="module_SearchContainer--module.exports+updateContact"></a>

#### module.exports.updateContact(record)
Updates the contact data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| record | <code>Object</code> | The new contact record. |

<a name="module_SearchContainer--module.exports+renderedCallback"></a>

#### module.exports.renderedCallback()
Callback invoked once the component has been rendered.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+handleContactPickedEvent"></a>

#### module.exports.handleContactPickedEvent()
Handles a contact being picked.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+handleContactClicked"></a>

#### module.exports.handleContactClicked(event)
Handles the event when a contact is clicked.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event. |

<a name="module_SearchContainer--module.exports+handleUpdateResultsEvent"></a>

#### module.exports.handleUpdateResultsEvent(event)
Handles the event to update the search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The results update event. |

<a name="module_SearchContainer--module.exports+handleCallRequestFromResults"></a>

#### module.exports.handleCallRequestFromResults(event)
Handles the event to initiate a call from the search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The call request event. |

<a name="module_SearchContainer--module.exports+handleTextMessageEvent"></a>

#### module.exports.handleTextMessageEvent(event)
Handles the event to initiate a call from the search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The call request event. |

<a name="module_SearchContainer--module.exports+handleContactAssign"></a>

#### module.exports.handleContactAssign(event)
Assigns a specific contact.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The contact assignment event. |

<a name="module_SearchContainer--module.exports+handleCallRequest"></a>

#### module.exports.handleCallRequest()
Handles the request to initiate a call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+handleBackToResults"></a>

#### module.exports.handleBackToResults()
Handles the action to navigate back to the results section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+handleClearContactData"></a>

#### module.exports.handleClearContactData()
Clears the contact data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+handleResetBeforeSearch"></a>

#### module.exports.handleResetBeforeSearch()
Resets the necessary fields before initiating a search operation.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+handleSearch"></a>

#### module.exports.handleSearch()
Initiates the search operation based on the input value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+search"></a>

#### module.exports.search(searchKey)
Executes the search operation based on the provided search key.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| searchKey | <code>string</code> | The key to search for. |

<a name="module_SearchContainer--module.exports+handleLoadMoreResults"></a>

#### module.exports.handleLoadMoreResults(event)
Handles the event to load more search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The load more results event. |

<a name="module_SearchContainer--module.exports+handleChangeSection"></a>

#### module.exports.handleChangeSection(section)
Handles the display and functionality of different sections in the component.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| section | <code>string</code> | The section identifier. |

<a name="module_SearchContainer--module.exports+setContactSection"></a>

#### module.exports.setContactSection()
Sets the view to the contact section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+setResultsSection"></a>

#### module.exports.setResultsSection()
Sets the view to the results section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+setNodataSection"></a>

#### module.exports.setNodataSection()
Sets the view to the no-data section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports+setDefaultSection"></a>

#### module.exports.setDefaultSection()
Sets the view to the default section.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  
<a name="module_SearchContainer--module.exports..handleAddPersonToCampaign"></a>

#### module.exports~handleAddPersonToCampaign(event)
Dispatches a custom event to add a person to a campaign, using details from the original event payload.

**Kind**: inner method of [<code>module.exports</code>](#exp_module_SearchContainer--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object containing the details of the person to be added. |

<a name="module_SearchResults"></a>

## SearchResults
This module defines a Lightning Web Component for displaying search results.

**Requires**: <code>module:lwc</code>, <code>module:c/customLabelsUtils</code>, <code>module:c/utils</code>  

* [SearchResults](#module_SearchResults)
    * [module.exports](#exp_module_SearchResults--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_SearchResults--module.exports_new)
        * [.disableMessageButton](#module_SearchResults--module.exports+disableMessageButton)
        * [.labels](#module_SearchResults--module.exports+labels)
        * [.connectedCallback()](#module_SearchResults--module.exports+connectedCallback)
        * [.handleContactClicked(event)](#module_SearchResults--module.exports+handleContactClicked)
        * [.handleAddPersonToCampaign(event)](#module_SearchResults--module.exports+handleAddPersonToCampaign)
        * [.handleCallRequestFromResults(event)](#module_SearchResults--module.exports+handleCallRequestFromResults)
        * [.handleSendTextMessage(event)](#module_SearchResults--module.exports+handleSendTextMessage)
        * [.handleLoadMoreResults(event)](#module_SearchResults--module.exports+handleLoadMoreResults)
        * [.handlePrepareContact(event)](#module_SearchResults--module.exports+handlePrepareContact)

<a name="exp_module_SearchResults--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_SearchResults--module.exports_new"></a>

#### new module.exports()
A class responsible for rendering and managing search results, handling user interactions
             with the results, and emitting appropriate events based on user actions.

<a name="module_SearchResults--module.exports+disableMessageButton"></a>

#### module.exports.disableMessageButton
Checks if the sms feature is enabled.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  
**Getter**:   
<a name="module_SearchResults--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  
<a name="module_SearchResults--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  
<a name="module_SearchResults--module.exports+handleContactClicked"></a>

#### module.exports.handleContactClicked(event)
Handles the event when a contact is clicked.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event. |

<a name="module_SearchResults--module.exports+handleAddPersonToCampaign"></a>

#### module.exports.handleAddPersonToCampaign(event)
Stops event propagation and dispatches a custom event to add a person to a campaign, using dataset information from the current target of the event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object, where the current target's dataset contains the person's details to be added. |

<a name="module_SearchResults--module.exports+handleCallRequestFromResults"></a>

#### module.exports.handleCallRequestFromResults(event)
Handles the call request from the displayed search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The call request event. |

<a name="module_SearchResults--module.exports+handleSendTextMessage"></a>

#### module.exports.handleSendTextMessage(event)
Handles the call request from the displayed search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The call request event. |

<a name="module_SearchResults--module.exports+handleLoadMoreResults"></a>

#### module.exports.handleLoadMoreResults(event)
Handles the event to load more search results.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The load more results event. |

<a name="module_SearchResults--module.exports+handlePrepareContact"></a>

#### module.exports.handlePrepareContact(event)
Prepares the contact data before emitting any events.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SearchResults--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The contact preparation event. |

<a name="module_SipLibController"></a>

## SipLibController
This module defines a Lightning Web Component for handling SIP based communication using the JsSIP library.

**Requires**: <code>module:lwc</code>, <code>module:@salesforce/resourceUrl/jssip3100min</code>, <code>module:lightning/platformResourceLoader</code>, <code>module:lightning/messageService</code>, <code>module:c/communicationUtils</code>, <code>module:c/constants</code>, <code>module:c/customLabelsUtils</code>, <code>module:c/utils</code>  

* [SipLibController](#module_SipLibController)
    * [module.exports](#exp_module_SipLibController--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_SipLibController--module.exports_new)
        * [.appSettings](#module_SipLibController--module.exports+appSettings) -- <code>Object</code>
        * [.appSettings](#module_SipLibController--module.exports+appSettings)
        * [.userData](#module_SipLibController--module.exports+userData) -- <code>Object</code>
        * [.userData](#module_SipLibController--module.exports+userData)
        * [.defaultDevices](#module_SipLibController--module.exports+defaultDevices) -- <code>Object</code>
        * [.defaultDevices](#module_SipLibController--module.exports+defaultDevices)
        * [.agentStatus](#module_SipLibController--module.exports+agentStatus) -- <code>string</code>
        * [.agentStatus](#module_SipLibController--module.exports+agentStatus)
        * [.labels](#module_SipLibController--module.exports+labels)
        * [.connectedCallback()](#module_SipLibController--module.exports+connectedCallback)
        * [.disconnectedCallback()](#module_SipLibController--module.exports+disconnectedCallback)
        * [.renderedCallback()](#module_SipLibController--module.exports+renderedCallback)
        * [.initializeJsSip()](#module_SipLibController--module.exports+initializeJsSip)
        * [.handleIncomingCall(newSession, completeSession, cmpThis)](#module_SipLibController--module.exports+handleIncomingCall)
        * [.handleOutgoingCall(newSession, completeSession, cmpThis)](#module_SipLibController--module.exports+handleOutgoingCall)
        * [.handleSessionState(state)](#module_SipLibController--module.exports+handleSessionState)
        * [.handleRegistration(status)](#module_SipLibController--module.exports+handleRegistration)
        * [.handleAgentStatusChange(agentStatus)](#module_SipLibController--module.exports+handleAgentStatusChange)
        * [.handleInformParentAboutNewSession(phone)](#module_SipLibController--module.exports+handleInformParentAboutNewSession)
        * [.handleMissedCall(phone, missedCall, uniqueCallId, inProgress)](#module_SipLibController--module.exports+handleMissedCall)
        * [.handleHoldCall()](#module_SipLibController--module.exports+handleHoldCall)
        * [.handleUnholdCall()](#module_SipLibController--module.exports+handleUnholdCall)
        * [.handleMuteCall()](#module_SipLibController--module.exports+handleMuteCall)
        * [.handleUnmuteCall()](#module_SipLibController--module.exports+handleUnmuteCall)
        * [.handleDtmf(event)](#module_SipLibController--module.exports+handleDtmf)
        * [.handleTerminateCall()](#module_SipLibController--module.exports+handleTerminateCall)
        * [.answerCall()](#module_SipLibController--module.exports+answerCall)
        * [.makeCall(callRequest)](#module_SipLibController--module.exports+makeCall)
        * [.changeAgentStatus(event)](#module_SipLibController--module.exports+changeAgentStatus)
        * [.logoutAgent()](#module_SipLibController--module.exports+logoutAgent)

<a name="exp_module_SipLibController--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_SipLibController--module.exports_new"></a>

#### new module.exports()
A class for managing SIP based communication using the JsSIP library, which helps in initiating,
             managing, and terminating SIP sessions. It also handles the SIP registration and various SIP events.

<a name="module_SipLibController--module.exports+appSettings"></a>

#### module.exports.appSettings -- <code>Object</code>
Getter for the appSettings value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Returns**: <code>Object</code> - The current appSettings object.  
**Api**:   
**Getter**:   
<a name="module_SipLibController--module.exports+appSettings"></a>

#### module.exports.appSettings
Setter for the appSettings value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new appSettings object. |

<a name="module_SipLibController--module.exports+userData"></a>

#### module.exports.userData -- <code>Object</code>
Getter for the userData value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Returns**: <code>Object</code> - The current userData object.  
**Api**:   
**Getter**:   
<a name="module_SipLibController--module.exports+userData"></a>

#### module.exports.userData
Setter for the userData value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new userData object. |

<a name="module_SipLibController--module.exports+defaultDevices"></a>

#### module.exports.defaultDevices -- <code>Object</code>
Getter for the defaultDevices value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Returns**: <code>Object</code> - The current defaultDevices object.  
**Getter**:   
<a name="module_SipLibController--module.exports+defaultDevices"></a>

#### module.exports.defaultDevices
Setter for the defaultDevices value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new defaultDevices object. |

<a name="module_SipLibController--module.exports+agentStatus"></a>

#### module.exports.agentStatus -- <code>string</code>
Getter for the agentStatus value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Returns**: <code>string</code> - The current agentStatus value.  
**Api**:   
**Getter**:   
<a name="module_SipLibController--module.exports+agentStatus"></a>

#### module.exports.agentStatus
Setter for the agentStatus value.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
**Setter**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | The new agentStatus value. |

<a name="module_SipLibController--module.exports+labels"></a>

#### module.exports.labels
Proxy wrapper for the labelsList, providing a fallback label in case the requested label is missing.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
<a name="module_SipLibController--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
<a name="module_SipLibController--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
<a name="module_SipLibController--module.exports+renderedCallback"></a>

#### module.exports.renderedCallback()
Lifecycle method called after every render of the component. Used for initializing the JsSIP library.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
<a name="module_SipLibController--module.exports+initializeJsSip"></a>

#### module.exports.initializeJsSip()
Initializes the JsSIP library with provided user configuration and sets up various SIP events.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
<a name="module_SipLibController--module.exports+handleIncomingCall"></a>

#### module.exports.handleIncomingCall(newSession, completeSession, cmpThis)
Handles incoming SIP calls by setting up various SIP events and configurations.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| newSession | <code>Object</code> | The SIP session object for the incoming call. |
| completeSession | <code>function</code> | A callback function to be called upon completion or termination of the session. |
| cmpThis | <code>Object</code> | The current context of the component. |

<a name="module_SipLibController--module.exports+handleOutgoingCall"></a>

#### module.exports.handleOutgoingCall(newSession, completeSession, cmpThis)
Handles outgoing SIP calls by setting up various SIP events and configurations.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| newSession | <code>Object</code> | The SIP session object for the outgoing call. |
| completeSession | <code>function</code> | A callback function to be called upon completion or termination of the session. |
| cmpThis | <code>Object</code> | The current context of the component. |

<a name="module_SipLibController--module.exports+handleSessionState"></a>

#### module.exports.handleSessionState(state)
Handles the various states of a SIP session and dispatches a 'sessionstatechange' event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>string</code> | The current state of the SIP session. |

<a name="module_SipLibController--module.exports+handleRegistration"></a>

#### module.exports.handleRegistration(status)
Dispatches a 'registrationstatuschange' event to notify of changes in SIP registration status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>string</code> | The registration status. |

<a name="module_SipLibController--module.exports+handleAgentStatusChange"></a>

#### module.exports.handleAgentStatusChange(agentStatus)
Dispatches an 'agentstatuschange' event to notify of changes in agent status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| agentStatus | <code>string</code> | The current status of the agent. |

<a name="module_SipLibController--module.exports+handleInformParentAboutNewSession"></a>

#### module.exports.handleInformParentAboutNewSession(phone)
Dispatches a 'newsession' event to notify of a new SIP call session.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| phone | <code>string</code> | The phone number associated with the new session. |

<a name="module_SipLibController--module.exports+handleMissedCall"></a>

#### module.exports.handleMissedCall(phone, missedCall, uniqueCallId, inProgress)
Dispatches a 'missedcall' event to notify of missed calls.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| phone | <code>string</code> | The phone number of the missed call. |
| missedCall | <code>boolean</code> | Indicates whether the call was missed or not. |
| uniqueCallId | <code>string</code> | The unique ID associated with the call. |
| inProgress | <code>boolean</code> | Indicates whether the call is still in progress. |

<a name="module_SipLibController--module.exports+handleHoldCall"></a>

#### module.exports.handleHoldCall()
Places the current SIP call session on hold.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_SipLibController--module.exports+handleUnholdCall"></a>

#### module.exports.handleUnholdCall()
Resumes a SIP call session that was previously on hold.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_SipLibController--module.exports+handleMuteCall"></a>

#### module.exports.handleMuteCall()
Mutes the current SIP call session.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_SipLibController--module.exports+handleUnmuteCall"></a>

#### module.exports.handleUnmuteCall()
Unmutes the current SIP call session that was muted.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_SipLibController--module.exports+handleDtmf"></a>

#### module.exports.handleDtmf(event)
Sends a DTMF (Dual-Tone Multi-Frequency) signal during a SIP call session.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the DTMF signal data. |

<a name="module_SipLibController--module.exports+handleTerminateCall"></a>

#### module.exports.handleTerminateCall()
Terminates an ongoing SIP call session.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_SipLibController--module.exports+answerCall"></a>

#### module.exports.answerCall()
Answers an incoming SIP call.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_SipLibController--module.exports+makeCall"></a>

#### module.exports.makeCall(callRequest)
Initiates an outgoing SIP call to the provided phone number.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| callRequest | <code>Object</code> | The call request object containing the phone number to call. |

<a name="module_SipLibController--module.exports+changeAgentStatus"></a>

#### module.exports.changeAgentStatus(event)
Changes the status of the SIP agent based on the event detail.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the agent status to change to. |

<a name="module_SipLibController--module.exports+logoutAgent"></a>

#### module.exports.logoutAgent()
Logs out the SIP agent by terminating ongoing sessions and unregistering the user agent.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_SipLibController--module.exports)  
**Api**:   
<a name="module_StatusChanger"></a>

## StatusChanger
This module defines a Lightning Web Component for changing and displaying the agent's status.

**Requires**: <code>module:lwc</code>, <code>module:c/constants</code>, <code>module:c/utils</code>, <code>module:lightning/messageService</code>, <code>module:c/communicationUtils</code>, <code>module:c/customLabelsUtils</code>  

* [StatusChanger](#module_StatusChanger)
    * [module.exports](#exp_module_StatusChanger--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_StatusChanger--module.exports_new)
        * [.dotClass](#module_StatusChanger--module.exports+dotClass) -- <code>string</code>
        * [.labels](#module_StatusChanger--module.exports+labels)
        * [.agentStatus()](#module_StatusChanger--module.exports+agentStatus) -- <code>Object</code>
        * [.agentStatus(value)](#module_StatusChanger--module.exports+agentStatus)
        * [.connectedCallback()](#module_StatusChanger--module.exports+connectedCallback)
        * [.loadOptions()](#module_StatusChanger--module.exports+loadOptions) -- <code>void</code>
        * [.disconnectedCallback()](#module_StatusChanger--module.exports+disconnectedCallback)
        * [.toggleDropdown()](#module_StatusChanger--module.exports+toggleDropdown)
        * [.handleSelect(event)](#module_StatusChanger--module.exports+handleSelect)
        * [.updateAgentStatus(newStatus)](#module_StatusChanger--module.exports+updateAgentStatus)

<a name="exp_module_StatusChanger--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_StatusChanger--module.exports_new"></a>

#### new module.exports()
A class responsible for changing and displaying the agent's status, including the ability to toggle
             between different status options and emit relevant events based on user actions.

<a name="module_StatusChanger--module.exports+dotClass"></a>

#### module.exports.dotClass -- <code>string</code>
Returns the appropriate CSS class based on the agent's current status.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
**Returns**: <code>string</code> - The CSS class corresponding to the agent's status.  
**Getter**:   
<a name="module_StatusChanger--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
<a name="module_StatusChanger--module.exports+agentStatus"></a>

#### module.exports.agentStatus() -- <code>Object</code>
Getter for the agent status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
**Returns**: <code>Object</code> - The current agent status.  
<a name="module_StatusChanger--module.exports+agentStatus"></a>

#### module.exports.agentStatus(value)
Setter for the agent status, updates agent status parameter based on new value.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new agent status. |

<a name="module_StatusChanger--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
<a name="module_StatusChanger--module.exports+loadOptions"></a>

#### module.exports.loadOptions() -- <code>void</code>
Loads the status options for the dropdown.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
<a name="module_StatusChanger--module.exports+disconnectedCallback"></a>

#### module.exports.disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
<a name="module_StatusChanger--module.exports+toggleDropdown"></a>

#### module.exports.toggleDropdown()
Toggles the visibility of the status dropdown.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
<a name="module_StatusChanger--module.exports+handleSelect"></a>

#### module.exports.handleSelect(event)
Handles the selection of a status option and dispatches an event with the selected status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The select event. |

<a name="module_StatusChanger--module.exports+updateAgentStatus"></a>

#### module.exports.updateAgentStatus(newStatus)
Updates the displayed agent status.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_StatusChanger--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| newStatus | <code>string</code> | The new status to be set for the agent. |

<a name="module_UserRegister"></a>

## UserRegister
This module defines a Lightning Web Component for user registration,
             specifically for SIP (Session Initiation Protocol) user registration.

**Requires**: <code>module:lwc</code>, <code>module:lightning/messageService</code>, <code>module:c/communicationUtils</code>, <code>module:c/customLabelsUtils</code>, <code>module:c/utils</code>, <code>module:c/constants</code>  

* [UserRegister](#module_UserRegister)
    * [module.exports](#exp_module_UserRegister--module.exports) ÔçÉ <code>LightningElement</code> --
        * [new module.exports()](#new_module_UserRegister--module.exports_new)
        * [.labels](#module_UserRegister--module.exports+labels)
        * [.userData()](#module_UserRegister--module.exports+userData) -- <code>Object</code>
        * [.userData(value)](#module_UserRegister--module.exports+userData)
        * [.sipWebsocket()](#module_UserRegister--module.exports+sipWebsocket) -- <code>String</code>
        * [.sipWebsocket(value)](#module_UserRegister--module.exports+sipWebsocket)
        * [.connectedCallback()](#module_UserRegister--module.exports+connectedCallback)
        * [.notAdmin()](#module_UserRegister--module.exports+notAdmin) -- <code>Boolean</code>
        * [.showFirstRunAlert()](#module_UserRegister--module.exports+showFirstRunAlert) -- <code>Boolean</code>
        * [.smsFeatureAvailable()](#module_UserRegister--module.exports+smsFeatureAvailable) -- <code>Boolean</code>
        * [.sendShowSpinnerMessage()](#module_UserRegister--module.exports+sendShowSpinnerMessage)
        * [.sendHideSpinnerMessage()](#module_UserRegister--module.exports+sendHideSpinnerMessage)
        * [.handleSipLoginChange(event)](#module_UserRegister--module.exports+handleSipLoginChange)
        * [.handleSipPasswordChange(event)](#module_UserRegister--module.exports+handleSipPasswordChange)
        * [.handleWebsocketAddressChange(event)](#module_UserRegister--module.exports+handleWebsocketAddressChange)
        * [.handleAgentPhoneChange(event)](#module_UserRegister--module.exports+handleAgentPhoneChange)
        * [.handleSave()](#module_UserRegister--module.exports+handleSave)
        * [.handleSendCredentialsEvent()](#module_UserRegister--module.exports+handleSendCredentialsEvent)
        * [.generateSipUri()](#module_UserRegister--module.exports+generateSipUri)
        * [.openCreateVoipStudioAccount()](#module_UserRegister--module.exports+openCreateVoipStudioAccount)
        * [.handleConfirm()](#module_UserRegister--module.exports+handleConfirm)
        * [.generatePassword()](#module_UserRegister--module.exports+generatePassword) -- <code>String</code>
        * [.isPasswordValid()](#module_UserRegister--module.exports+isPasswordValid) -- <code>Boolean</code>
        * [.showToast(title, message, variant)](#module_UserRegister--module.exports+showToast)

<a name="exp_module_UserRegister--module.exports"></a>

### module.exports ÔçÉ <code>LightningElement</code> --
**Kind**: Exported class  
**Extends**: <code>LightningElement</code>  
<a name="new_module_UserRegister--module.exports_new"></a>

#### new module.exports()
A class for handling SIP user registration. It manages user inputs
             for SIP login, password, and WebSocket validates them,
             and emits a custom event with the provided credentials.

<a name="module_UserRegister--module.exports+labels"></a>

#### module.exports.labels
Provides a proxy for label list, defaulting to 'label_error' if a specific label is not found.

**Kind**: instance property of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+userData"></a>

#### module.exports.userData() -- <code>Object</code>
Getter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>Object</code> - The current user data.  
<a name="module_UserRegister--module.exports+userData"></a>

#### module.exports.userData(value)
Setter for the user data.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="module_UserRegister--module.exports+sipWebsocket"></a>

#### module.exports.sipWebsocket() -- <code>String</code>
Getter for the WebSocket address.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>String</code> - The current WebSocket address.  
<a name="module_UserRegister--module.exports+sipWebsocket"></a>

#### module.exports.sipWebsocket(value)
Setter for the WebSocket address.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>String</code> | The new WebSocket address. |

<a name="module_UserRegister--module.exports+connectedCallback"></a>

#### module.exports.connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+notAdmin"></a>

#### module.exports.notAdmin() -- <code>Boolean</code>
Returns the negation of the `isAdmin` property.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>Boolean</code> - - The negation of the `isAdmin` property.  
<a name="module_UserRegister--module.exports+showFirstRunAlert"></a>

#### module.exports.showFirstRunAlert() -- <code>Boolean</code>
Returns a boolean indicating whether the component is in its first run.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>Boolean</code> - - A boolean indicating whether the component is in its first run.  
<a name="module_UserRegister--module.exports+smsFeatureAvailable"></a>

#### module.exports.smsFeatureAvailable() -- <code>Boolean</code>
Getter that determines if the user should see text messages settings.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>Boolean</code> - Returns true if the user has access to text messages settings due to feature availability.  
<a name="module_UserRegister--module.exports+sendShowSpinnerMessage"></a>

#### module.exports.sendShowSpinnerMessage()
Publikuje wiadomo┼Ť─ç pokazuj─ůc─ů spinner.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+sendHideSpinnerMessage"></a>

#### module.exports.sendHideSpinnerMessage()
Publishes a hide spinner message to the message context.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+handleSipLoginChange"></a>

#### module.exports.handleSipLoginChange(event)
Updates the `sipLogin` property based on user input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The input change event. |

<a name="module_UserRegister--module.exports+handleSipPasswordChange"></a>

#### module.exports.handleSipPasswordChange(event)
Updates the `sipPassword` property based on user input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The input change event. |

<a name="module_UserRegister--module.exports+handleWebsocketAddressChange"></a>

#### module.exports.handleWebsocketAddressChange(event)
Updates the `sipWebsocket` property based on user input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The input change event. |

<a name="module_UserRegister--module.exports+handleAgentPhoneChange"></a>

#### module.exports.handleAgentPhoneChange(event)
Updates the `agentPhone` property based on user input.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The input change event. |

<a name="module_UserRegister--module.exports+handleSave"></a>

#### module.exports.handleSave()
Handles the user's request to save the provided credentials.
             It validates the credentials, generates a SIP URI, and dispatches a custom event.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+handleSendCredentialsEvent"></a>

#### module.exports.handleSendCredentialsEvent()
Dispatches a custom event with the provided SIP credentials.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+generateSipUri"></a>

#### module.exports.generateSipUri()
Generates a SIP URI using the provided `sipWebsocket` and `sipLogin` properties.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+openCreateVoipStudioAccount"></a>

#### module.exports.openCreateVoipStudioAccount()
Opens the VoipStudio account creation form and populates it with user details.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+handleConfirm"></a>

#### module.exports.handleConfirm()
Handles the confirm action for creating a VoipStudio account.
             Validates the password and sends a request to create the account.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
<a name="module_UserRegister--module.exports+generatePassword"></a>

#### module.exports.generatePassword() -- <code>String</code>
Generates a random password that meets security requirements.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>String</code> - The generated password.  
<a name="module_UserRegister--module.exports+isPasswordValid"></a>

#### module.exports.isPasswordValid() -- <code>Boolean</code>
Validates the generated password to ensure it meets security requirements.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  
**Returns**: <code>Boolean</code> - True if the password is valid, false otherwise.  
<a name="module_UserRegister--module.exports+showToast"></a>

#### module.exports.showToast(title, message, variant)
Displays a toast message with the specified title, message, and variant.

**Kind**: instance method of [<code>module.exports</code>](#exp_module_UserRegister--module.exports)  

| Param | Type | Description |
| --- | --- | --- |
| title | <code>String</code> | The title of the toast message. |
| message | <code>String</code> | The message of the toast. |
| variant | <code>String</code> | The variant of the toast (e.g., 'success', 'error'). |

<a name="module_Utils"></a>

## Utils
This module defines a set of utility functions for Lightning Web Components
             which assist in showing toast messages, animations, invoking methods, and more.

**Requires**: <code>module:lightning/platformShowToastEvent</code>  

* [Utils](#module_Utils)
    * _static_
        * [.showToastMessage(component, title, message, variant, [mode])](#module_Utils.showToastMessage)
        * [.universalErrorHandler(exception, component)](#module_Utils.universalErrorHandler)
        * [.sendConnectedChildEvent(componentInstance, componentName)](#module_Utils.sendConnectedChildEvent) -- <code>void</code>
        * [.sendDisconnectedChildEvent(componentInstance, componentName)](#module_Utils.sendDisconnectedChildEvent) -- <code>void</code>
        * [.startAnimation(currentTarget)](#module_Utils.startAnimation)
        * [.stopAnimation(currentTarget)](#module_Utils.stopAnimation)
        * [.toggleImageSource(elementClass, toggleCondition)](#module_Utils.toggleImageSource)
        * [.invokeChildMethod(parentCmp, childCmpName, funcName, args)](#module_Utils.invokeChildMethod) -- <code>Promise</code>
        * [.initializeFieldLabels(context, fieldName)](#module_Utils.initializeFieldLabels)
        * [.comparePhoneNumbers(phone1, phone2)](#module_Utils.comparePhoneNumbers) -- <code>boolean</code>
    * _inner_
        * [~waitForFieldAndExecute(context, fieldName, callback)](#module_Utils..waitForFieldAndExecute)
        * [~prepareFieldLabelsProxy(fieldLabels)](#module_Utils..prepareFieldLabelsProxy) -- <code>Proxy</code>
        * [~clearPhoneNumber(phoneNumber)](#module_Utils..clearPhoneNumber) -- <code>string</code>

<a name="module_Utils.showToastMessage"></a>

### Utils.showToastMessage(component, title, message, variant, [mode])
Shows a toast message with the provided parameters.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| component | <code>object</code> |  | The Lightning component instance to display the toast message in. |
| title | <code>string</code> |  | The title for the toast. |
| message | <code>string</code> |  | The main message for the toast. |
| variant | <code>string</code> |  | The visual variant for the toast, e.g., 'success' or 'error'. |
| [mode] | <code>string</code> | <code>&quot;&#x27;dismissible&#x27;&quot;</code> | The mode for the toast, defaults to 'dismissible'. |

<a name="module_Utils.universalErrorHandler"></a>

### Utils.universalErrorHandler(exception, component)
Handles any error in LWC components by displaying a toast message with the error message.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| exception | <code>object</code> | The error object returned from either Apex method or JavaScript try/catch. |
| component | <code>object</code> | The Lightning component instance to display the toast message in. |

<a name="module_Utils.sendConnectedChildEvent"></a>

### Utils.sendConnectedChildEvent(componentInstance, componentName) -- <code>void</code>
Dispatches a 'connected' event with the component's name from the given component instance.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| componentInstance | <code>object</code> | The Lightning component instance dispatching the event. |
| componentName | <code>string</code> | The name of the component. |

<a name="module_Utils.sendDisconnectedChildEvent"></a>

### Utils.sendDisconnectedChildEvent(componentInstance, componentName) -- <code>void</code>
Dispatches a 'disconnected' event with the component's name from the given component instance.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| componentInstance | <code>object</code> | The Lightning component instance dispatching the event. |
| componentName | <code>string</code> | The name of the component. |

<a name="module_Utils.startAnimation"></a>

### Utils.startAnimation(currentTarget)
Starts an animation by changing the image source to the animated version.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| currentTarget | <code>object</code> | The DOM element that has the image. |

<a name="module_Utils.stopAnimation"></a>

### Utils.stopAnimation(currentTarget)
Stops an animation by reverting the image source to the static version.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| currentTarget | <code>object</code> | The DOM element that has the image. |

<a name="module_Utils.toggleImageSource"></a>

### Utils.toggleImageSource(elementClass, toggleCondition)
Toggles the image source between static and animation URLs.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| elementClass | <code>object</code> | The class of the DOM element that contains the image. |
| toggleCondition | <code>boolean</code> | The condition to decide which image URL to use. |

<a name="module_Utils.invokeChildMethod"></a>

### Utils.invokeChildMethod(parentCmp, childCmpName, funcName, args) -- <code>Promise</code>
Invokes a method on a child component from its parent.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  
**Returns**: <code>Promise</code> - - A promise that resolves with the result of the invoked method or rejects with an error.  

| Param | Type | Description |
| --- | --- | --- |
| parentCmp | <code>object</code> | The parent Lightning component instance. |
| childCmpName | <code>string</code> | The name/variable referencing the child component on the parent. |
| funcName | <code>string</code> | The name of the function to be invoked. |
| args | <code>Array</code> | The arguments to be passed to the function. |

<a name="module_Utils.initializeFieldLabels"></a>

### Utils.initializeFieldLabels(context, fieldName)
Waits for field labels to be available and then creates a proxy for them.

**Kind**: static method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | The context within which the field labels exist (usually 'this' in a component). |
| fieldName | <code>string</code> | The name of the field labels property. |

<a name="module_Utils.comparePhoneNumbers"></a>

### Utils.comparePhoneNumbers(phone1, phone2) -- <code>boolean</code>
Compares two phone numbers by their last 9 digits

**Kind**: static method of [<code>Utils</code>](#module_Utils)  
**Returns**: <code>boolean</code> - True if last 9 digits match, false otherwise  

| Param | Type | Description |
| --- | --- | --- |
| phone1 | <code>string</code> | First phone number to compare |
| phone2 | <code>string</code> | Second phone number to compare |

<a name="module_Utils..waitForFieldAndExecute"></a>

### Utils~waitForFieldAndExecute(context, fieldName, callback)
Waits for a truthy value to be assigned to a specified field,
             and then applies a given callback to it.

**Kind**: inner method of [<code>Utils</code>](#module_Utils)  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | The context within which to check the field value (usually 'this' in a component). |
| fieldName | <code>string</code> | The name of the field to be checked. |
| callback | <code>function</code> | The callback to execute once the field has a truthy value. |

<a name="module_Utils..prepareFieldLabelsProxy"></a>

### Utils~prepareFieldLabelsProxy(fieldLabels) -- <code>Proxy</code>
Creates a proxy to handle field labels, providing a default value if a property is missing.

**Kind**: inner method of [<code>Utils</code>](#module_Utils)  
**Returns**: <code>Proxy</code> - - A proxy wrapped around the fieldLabels object.  

| Param | Type | Description |
| --- | --- | --- |
| fieldLabels | <code>object</code> | The object containing field labels. |

<a name="module_Utils..clearPhoneNumber"></a>

### Utils~clearPhoneNumber(phoneNumber) -- <code>string</code>
Cleans a phone number by removing non-digit characters

**Kind**: inner method of [<code>Utils</code>](#module_Utils)  
**Returns**: <code>string</code> - Cleaned phone number containing only digits  

| Param | Type | Description |
| --- | --- | --- |
| phoneNumber | <code>string</code> | The phone number to clean |

<a name="tasksButtonClass"></a>

## tasksButtonClass -- <code>String</code>
If the tasks section is visible, returns a CSS class indicating an active (green background) state; otherwise, returns a class for an inactive (white background) state.

**Kind**: global variable  
**Returns**: <code>String</code> - The CSS class for the tasks button.  
**Get**:   
<a name="campaignsButtonClass"></a>

## campaignsButtonClass -- <code>String</code>
If the tasks section is not visible, returns a CSS class indicating an active (green background) state; otherwise, returns a class for an inactive (white background) state.

**Kind**: global variable  
**Returns**: <code>String</code> - The CSS class for the campaigns button.  
**Get**:   
<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="handleInput"></a>

## handleInput(event)
Event handler for user input in any of the form fields. Updates the `record` object with the new value.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the input field. |

<a name="addRecord"></a>

## addRecord()
Initiates the process to add a record in Salesforce, performs validations, and shows toast messages based on operation results.

**Kind**: global function  
<a name="validateInputs"></a>

## validateInputs() -- <code>boolean</code>
Validates the inputs based on the selected object type to ensure necessary fields are filled before creating a record. If fields are missing, constructs an error message.

**Kind**: global function  
**Returns**: <code>boolean</code> - - Returns `true` if validation is successful, `false` otherwise.  
<a name="prepareFields"></a>

## prepareFields() -- <code>Object</code>
Prepares a fields object for creating a record based on the selected object type and current input values.

**Kind**: global function  
**Returns**: <code>Object</code> - - An object containing field names as keys and user input values as values.  
<a name="handleSendRecordEvent"></a>

## handleSendRecordEvent(record)
Constructs a record object from the created Salesforce record and dispatches a 'recordcreated' event to notify parent components or listeners.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| record | <code>Object</code> | The record object returned from Salesforce after a successful record creation. |

<a name="close"></a>

## close()
Dispatches a 'close' event to notify parent components or listeners and clears input fields.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="disableAddButton"></a>

## disableAddButton() -- <code>boolean</code>
Determines if the Add button should be disabled based on campaign selection.

**Kind**: global function  
**Returns**: <code>boolean</code> - - True if the Add button should be disabled, false otherwise.  
<a name="handleChildCmpConnected"></a>

## handleChildCmpConnected(event)
Handles the event when a child component is connected.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the connected child component. |

<a name="handleChildCmpDisconnected"></a>

## handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleCampaignCreated"></a>

## handleCampaignCreated(event)
Handles the creation of a new campaign.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the created campaign. |

<a name="toggleAddCampaignScreen"></a>

## toggleAddCampaignScreen()
Toggles the visibility of the Add Campaign screen.

**Kind**: global function  
<a name="handleSelectedCampaign"></a>

## handleSelectedCampaign(event)
Handles the selection of a campaign.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the selected campaign. |

<a name="handleAddToCampaign"></a>

## handleAddToCampaign()
Adds the person to the selected campaign or campaign.

**Kind**: global function  
<a name="handleAddMemberToCampaign"></a>

## handleAddMemberToCampaign()
Adds a member to the selected campaign.

**Kind**: global function  
<a name="handleUpdateCampaign"></a>

## handleUpdateCampaign()
Updates the selected campaign with the new person added.

**Kind**: global function  
<a name="close"></a>

## close()
Closes the component and emits a close event.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="appSettings"></a>

## appSettings() -- <code>Object</code>
Getter for the application settings.

**Kind**: global function  
**Returns**: <code>Object</code> - The current application settings.  
<a name="appSettings"></a>

## appSettings(value)
Setter for the application settings, updates call results based on the new settings.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new application settings. |

<a name="options"></a>

## options() -- <code>Array</code>
Getter for options property that returns the list of available options.

**Kind**: global function  
**Returns**: <code>Array</code> - The current set of options.  
<a name="options"></a>

## options(value)
Setter for options property that updates the list of available options.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Array</code> | The new set of options to be used. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="handleInputChange"></a>

## handleInputChange(event)
Updates the value of a call result based on user input.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | Contains information about the input change. |

<a name="handleColorChange"></a>

## handleColorChange(event)
Changes the color of a specific call result item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | Contains the new color value and the index of the item. |

<a name="handleDelete"></a>

## handleDelete(event)
Deletes a call result item based on its index.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | Contains the index of the item to delete. |

<a name="handleAdd"></a>

## handleAdd()
Adds a new call result item with default values.

**Kind**: global function  
<a name="saveGlobalSettings"></a>

## saveGlobalSettings()
Saves the current settings by storing the selected objects and dispatches a close event.

**Kind**: global function  
<a name="validateValues"></a>

## validateValues() -- <code>Boolean</code>
Validates the values in 'callResults'. Ensures that there is at least one item present and that all items have non-empty values, showing toast messages for any validation errors.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Indicates whether the validation passed.  
<a name="close"></a>

## close()
Dispatches a close event to signal that the component should be closed.

**Kind**: global function  
<a name="handleUpdateParentSettings"></a>

## handleUpdateParentSettings()
Dispatches an event to update parent component settings with the current application settings.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Prepares the start of an animation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the animation. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop of an animation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the stop of the animation. |

<a name="handleInput"></a>

## handleInput(event)
Handles changes in input fields and updates the record object with new values.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the input field. |

<a name="handleConfirm"></a>

## handleConfirm() -- <code>void</code>
Dispatches a custom event called 'confirm' with the status as the event detail.

**Kind**: global function  
<a name="close"></a>

## close()
Dispatches a 'close' event to notify parent components or listeners.

**Kind**: global function  
<a name="selectedCampaign"></a>

## selectedCampaign() -- <code>Object</code>
Getter for the selectedCampaign value.

**Kind**: global function  
**Returns**: <code>Object</code> - The current selectedCampaign object.  
**Api**:   
<a name="selectedCampaign"></a>

## selectedCampaign(value)
Setter for the selectedCampaign value.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new selectedCampaign object. |

<a name="appSettings"></a>

## appSettings() -- <code>Object</code>
Getter for the application settings.

**Kind**: global function  
**Returns**: <code>Object</code> - The current application settings.  
<a name="appSettings"></a>

## appSettings(value)
Setter for the application settings, updates call results based on the new settings.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new application settings. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="disconnectedCallback"></a>

## disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: global function  
<a name="handleChildCmpConnected"></a>

## handleChildCmpConnected(event)
Handles the connection of child components, associating the event target with a property.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleChildCmpDisconnected"></a>

## handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleNameClick"></a>

## handleNameClick(event) -- <code>void</code>
Handles the click event and navigating to the record page.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleSelectedCampaign"></a>

## handleSelectedCampaign(event)
Processes the selection of a campaign, including fetching related campaign members and updating campaign statuses.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the selected campaign. |

<a name="setSelectedCampaign"></a>

## setSelectedCampaign(temp) -- <code>Promise.&lt;void&gt;</code>
Asynchronously sets the selected campaign state to a new value, ensuring state consistency.

**Kind**: global function  
**Returns**: <code>Promise.&lt;void&gt;</code> - A promise that resolves once the selected campaign has been updated.  

| Param | Type | Description |
| --- | --- | --- |
| temp | <code>Object</code> | The temporary campaign object representing the new state. |

<a name="fetchCampaignMembers"></a>

## fetchCampaignMembers(campaignId) -- <code>Promise</code>
Fetches campaign members for the selected campaign.

**Kind**: global function  
**Returns**: <code>Promise</code> - A promise that resolves with the fetched campaign members.  

| Param | Type | Description |
| --- | --- | --- |
| campaignId | <code>String</code> | The ID of the campaign. |

<a name="fetchQuickCampaignByCampaignId"></a>

## fetchQuickCampaignByCampaignId(campaignId) -- <code>Promise</code>
Fetches the quick campaign associated with the selected campaign.

**Kind**: global function  
**Returns**: <code>Promise</code> - A promise that resolves with the fetched quick campaign.  

| Param | Type | Description |
| --- | --- | --- |
| campaignId | <code>String</code> | The ID of the campaign. |

<a name="handleCampaignDifferences"></a>

## handleCampaignDifferences(temp, selectedCampaign)
Handles the differences between the selected campaign and the fetched quick campaign.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| temp | <code>Object</code> | The temporary campaign object. |
| selectedCampaign | <code>Object</code> | The currently selected campaign object. |

<a name="handleCreateQuickCampaign"></a>

## handleCreateQuickCampaign()
Creates a new quick campaign record for the selected campaign.

**Kind**: global function  
<a name="handleCallCampaign"></a>

## handleCallCampaign()
Triggers an event to start the calling process for the current selected campaign.

**Kind**: global function  
<a name="handleTextCampaign"></a>

## handleTextCampaign()
Triggers an event to start the texting campaign process for the current selected campaign.

**Kind**: global function  
<a name="handleUpdateCampaign"></a>

## handleUpdateCampaign(callingPersonId)
Invokes status update processes for campaign items, optionally focusing on a specific calling person by ID.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| callingPersonId | <code>String</code> | The ID of the person being called. This parameter is optional. |

<a name="isSalesforceCampaign"></a>

## isSalesforceCampaign() -- <code>Boolean</code>
Indicates whether the selected campaign is a Salesforce campaign.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the object is a Salesforce campaign, otherwise false.  
<a name="disableCampaignOptions"></a>

## disableCampaignOptions() -- <code>Boolean</code>
Computes a boolean value to enable or disable campaign options based on edit mode and campaign ID presence.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the options should be disabled, otherwise false.  
<a name="disableCallCampaignButton"></a>

## disableCallCampaignButton() -- <code>Boolean</code>
Computes a boolean value to enable or disable the Call Campaign button based on campaign JSON presence.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the button should be disabled, otherwise false.  
<a name="disableCreateButton"></a>

## disableCreateButton() -- <code>Boolean</code>
Computes a boolean value to enable or disable the Edit Campaign button based on the edit mode.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the button should be disabled, otherwise false.  
<a name="handleCampaignTypeChanged"></a>

## handleCampaignTypeChanged(event)
Handles the click event and toggles the edit mode.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Object</code> | The event object containing the campaign type. |

<a name="disableTextCampaignButton"></a>

## disableTextCampaignButton() -- <code>Boolean</code>
Computes a boolean value to enable or disable the Text Campaign button based on campaign JSON presence.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the button should be disabled, otherwise false.  
<a name="handleUpdateQuickCampaignRecord"></a>

## handleUpdateQuickCampaignRecord() -- <code>Promise.&lt;void&gt;</code>
Updates the user record with SIP credentials.

**Kind**: global function  
**Returns**: <code>Promise.&lt;void&gt;</code> - Represents the completion of an asynchronous operation.  
<a name="handleAddMembersToCampaign"></a>

## handleAddMembersToCampaign() -- <code>Promise.&lt;void&gt;</code>
Handles the addition of new members to the selected campaign.

**Kind**: global function  
**Returns**: <code>Promise.&lt;void&gt;</code> - Represents the completion of an asynchronous operation.  
<a name="handleCancelSave"></a>

## handleCancelSave()
Cancels the save operation and reverts the campaign changes.

**Kind**: global function  
<a name="handleUpdateCampaignItemsStatuses"></a>

## handleUpdateCampaignItemsStatuses(callingPersonId)
Handles the update of campaign items' statuses, optionally scrolling to a specific calling person.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| callingPersonId | <code>String</code> | The ID of the calling person to scroll to. |

<a name="scrollToElement"></a>

## scrollToElement(element)
Scrolls the main content to the provided element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element to scroll to. |

<a name="handleContactClicked"></a>

## handleContactClicked(event)
Handles the click event on a contact item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event. |

<a name="handleDragStart"></a>

## handleDragStart(event)
Handles the dragstart event on a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The dragstart event. |

<a name="handleDragOver"></a>

## handleDragOver(event)
Handles the dragover event on a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The dragover event. |

<a name="handleDragEnter"></a>

## handleDragEnter(event)
Handles the dragenter event on a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The dragenter event. |

<a name="handleDragLeave"></a>

## handleDragLeave(event)
Handles the dragleave event on a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The dragleave event. |

<a name="handleDragEnd"></a>

## handleDragEnd(event)
Handles the dragend event on a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The dragend event. |

<a name="handleDrop"></a>

## handleDrop(event)
Handles the drop event on a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The drop event. |

<a name="handleDeleteCampaignItem"></a>

## handleDeleteCampaignItem(event)
Handles the deletion of a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggered by the deletion action. |

<a name="handleResetStatus"></a>

## handleResetStatus(event)
Resets the status of a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggered by the reset status action. |

<a name="handleShowDetails"></a>

## handleShowDetails(event)
Shows the details of a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggered by the show details action. |

<a name="handleHideDetails"></a>

## handleHideDetails(event)
Hides the details of a campaign item.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggered by the hide details action. |

<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Prepares the start of an animation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the animation. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop of an animation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the stop of the animation. |

<a name="handleExit"></a>

## handleExit()
Emits an event to exit the settings interface.

**Kind**: global function  
<a name="toggleAddCampaignScreen"></a>

## toggleAddCampaignScreen()
Allows users to either show or hide the Add Campaign screen, facilitating the addition of a new campaign.

**Kind**: global function  
<a name="handleEditCampaign"></a>

## handleEditCampaign()
Sets the campaign that is about to be edited as the current selected campaign without changes and enables the edit mode.

**Kind**: global function  
<a name="toggleDeleteConfirmation"></a>

## toggleDeleteConfirmation()
Allows users to confirm or cancel the deletion of a campaign item by showing or hiding the delete confirmation modal.

**Kind**: global function  
<a name="handleRecordCreatedEvent"></a>

## handleRecordCreatedEvent(event)
Updates the selected campaign with the new record's details and toggles the Add Campaign screen's visibility.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>CustomEvent</code> | The event containing details about the created campaign record. |

<a name="handleMemberSelected"></a>

## handleMemberSelected(event) -- <code>Promise.&lt;void&gt;</code>
Updates the selected campaign with the new record's details and fetches the associated quick campaign.

**Kind**: global function  
**Returns**: <code>Promise.&lt;void&gt;</code> - A promise that resolves once the selected campaign has been updated.  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>CustomEvent</code> | The event containing details about the selected campaign. |

<a name="clearMemberLookup"></a>

## clearMemberLookup() -- <code>Promise.&lt;void&gt;</code>
Clears the member lookup component and resets all relevant fields.

**Kind**: global function  
**Returns**: <code>Promise.&lt;void&gt;</code> - A promise that resolves once the member lookup has been cleared.  
<a name="handleRecordDeleteEvent"></a>

## handleRecordDeleteEvent()
Handles the deletion of a campaign item, refreshes the campaign list, displays a success message, and toggles the delete confirmation modal.

**Kind**: global function  
<a name="appSettings"></a>

## appSettings() -- <code>Object</code>
Getter for the application settings.

**Kind**: global function  
**Returns**: <code>Object</code> - The current application settings.  
<a name="appSettings"></a>

## appSettings(value)
Setter for the application settings, updates call results based on the new settings.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new application settings. |

<a name="handleSelectedObjects"></a>

## handleSelectedObjects()
Updates the selected objects from the application settings.

**Kind**: global function  
<a name="restrictedSettings"></a>

## restrictedSettings() -- <code>Boolean</code>
Getter that determines if settings are restricted based on the admin status of the user.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Returns true if the user is not an admin, restricting access to certain settings.  
<a name="options"></a>

## options() -- <code>Array</code>
Getter for options property that returns the list of available options.

**Kind**: global function  
**Returns**: <code>Array</code> - The current set of options.  
<a name="options"></a>

## options(value)
Setter for options property that updates the list of available options.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Array</code> | The new set of options to be used. |

<a name="isAdmin"></a>

## isAdmin() -- <code>Boolean</code>
Getter for the admin status.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the user is an admin, false otherwise.  
<a name="isAdmin"></a>

## isAdmin(value)
Setter for the admin status.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The new admin status. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="handleChange"></a>

## handleChange(event)
Handles change events on the component, updating the list of selected objects.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The change event containing the updated value. |

<a name="saveGlobalSettings"></a>

## saveGlobalSettings()
Saves the current settings by storing the selected objects and dispatches a close event.

**Kind**: global function  
<a name="close"></a>

## close()
Dispatches a close event to signal that the component should be closed.

**Kind**: global function  
<a name="handleUpdateParentSettings"></a>

## handleUpdateParentSettings()
Dispatches an event to update parent component settings with the current application settings.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Prepares the start of an animation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the animation. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop of an animation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event triggering the stop of the animation. |

<a name="devices"></a>

## devices() -- <code>Object</code> \| <code>Object</code>
Getter for the list of devices.

**Kind**: global function  
<a name="devices"></a>

## devices(value) -- <code>void</code>
Setter for the list of devices.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The list of devices. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="loadDevices"></a>

## loadDevices() -- <code>void</code>
Fetches the list of devices.

**Kind**: global function  
<a name="handleChangeSpeaker"></a>

## handleChangeSpeaker(event) -- <code>void</code>
Handles the change event for the speaker dropdown.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The change event. |

<a name="handleChangeMicrophone"></a>

## handleChangeMicrophone(event) -- <code>void</code>
Handles the change event for the microphone dropdown.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The change event. |

<a name="handleSave"></a>

## handleSave()
Dispatches an event to update the devices.

**Kind**: global function  
<a name="handleDispatchUpdateDevices"></a>

## handleDispatchUpdateDevices()
Dispatches an event to update the devices.

**Kind**: global function  
<a name="close"></a>

## close()
Dispatches an event to close the modal.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="handleClick"></a>

## handleClick(event)
Captures the ID of the clicked button, updates the selected button state, and dispatches a 'itemselected' custom event with the clicked button's ID as detail.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The click event object. |

<a name="records"></a>

## records(value)
Setter for the records property.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The records to be assigned. |

<a name="records"></a>

## records() -- <code>Object</code>
Getter for the records property.

**Kind**: global function  
**Returns**: <code>Object</code> - The records.  
<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="handleChildCmpConnected"></a>

## handleChildCmpConnected(event)
Handles the event when a child component is connected.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing details of the connected child component. |

<a name="handleChildCmpDisconnected"></a>

## handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="initializeRecordsSelection"></a>

## initializeRecordsSelection() -- <code>void</code>
Initializes the records selection based on the `shouldSelectAll` property.

**Kind**: global function  
<a name="handleSelectAll"></a>

## handleSelectAll(event) -- <code>void</code>
Handles the event when the user clicks the 'Select All' checkbox.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleCheckboxChange"></a>

## handleCheckboxChange(event) -- <code>void</code>
Handles the change event when a checkbox is clicked.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleSelectedWhatId"></a>

## handleSelectedWhatId(event) -- <code>void</code>
Handles the event when a record is selected in the custom lookup component.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>CustomEvent</code> | The event object. |

<a name="handleSave"></a>

## handleSave()
Logs all selected records (their ID and Name) to the console.

**Kind**: global function  
<a name="handleSkip"></a>

## handleSkip()
Dispatches a 'skip' event to notify parent components or listeners.

**Kind**: global function  
<a name="handleCancel"></a>

## handleCancel()
Dispatches a 'cancel' event to notify parent components or listeners.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Prepares the start animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleExit"></a>

## handleExit(component) -- <code>Promise.&lt;void&gt;</code>
Handles the exit action

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |

<a name="handleQuickCampaignNavigation"></a>

## handleQuickCampaignNavigation(component) -- <code>Promise.&lt;void&gt;</code>
Handles the quick campaign navigation

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |

<a name="handleNextNavigation"></a>

## handleNextNavigation(component) -- <code>Promise.&lt;void&gt;</code>
Handles the next navigation

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |

<a name="finishNavigation"></a>

## finishNavigation(component, state) -- <code>Promise.&lt;void&gt;</code>
Finishes navigation

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |
| state | <code>object</code> | The state |

<a name="shouldShowMultipleRecords"></a>

## shouldShowMultipleRecords(component) -- <code>boolean</code>
Determines if we should show the multiple records screen

**Kind**: global function  
**Returns**: <code>boolean</code> - - True if we should show the multiple records screen  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |

<a name="shouldShowUnsavedChanges"></a>

## shouldShowUnsavedChanges(component) -- <code>boolean</code>
Determines if we should show the unsaved changes screen

**Kind**: global function  
**Returns**: <code>boolean</code> - - True if we should show the unsaved changes screen  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |

<a name="canShowScreens"></a>

## canShowScreens(component) -- <code>boolean</code>
Determines if we can show screens

**Kind**: global function  
**Returns**: <code>boolean</code> - - True if we can show screens  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |

<a name="handleIdleState"></a>

## handleIdleState(component, action, state) -- <code>Promise.&lt;void&gt;</code>
Handles the idle state

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |
| action | <code>string</code> | The action |
| state | <code>object</code> | The state |

<a name="handleStatusScreenState"></a>

## handleStatusScreenState(component, action, state) -- <code>Promise.&lt;void&gt;</code>
Handles the status screen state

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |
| action | <code>string</code> | The action |
| state | <code>object</code> | The state |

<a name="handleMultipleRecordsState"></a>

## handleMultipleRecordsState(component, action, state) -- <code>Promise.&lt;void&gt;</code>
Handles the multiple records state

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |
| action | <code>string</code> | The action |
| state | <code>object</code> | The state |

<a name="unsavedChangesState"></a>

## unsavedChangesState(component, action, state) -- <code>Promise.&lt;void&gt;</code>
Handles the unsaved changes state

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |
| action | <code>string</code> | The action |
| state | <code>object</code> | The state |

<a name="handleNavigation"></a>

## handleNavigation(component, action, state) -- <code>Promise.&lt;void&gt;</code>
Handles the navigation

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>object</code> | The component |
| action | <code>string</code> | The action |
| state | <code>object</code> | The state |

<a name="appSettings"></a>

## appSettings() -- <code>Object</code>
Getter for the app settings.

**Kind**: global function  
**Returns**: <code>Object</code> - The current app settings.  
<a name="appSettings"></a>

## appSettings(value)
Setter for the app settings.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new app settings. |

<a name="userData"></a>

## userData() -- <code>Object</code>
Getter for the user data.

**Kind**: global function  
**Returns**: <code>Object</code> - The current user data.  
<a name="userData"></a>

## userData(value)
Setter for the user data.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="sidePanelEnabled"></a>

## sidePanelEnabled() -- <code>Boolean</code>
Getter for the side panel enabled property.

**Kind**: global function  
**Returns**: <code>Boolean</code> - The current value of the side panel enabled property.  
<a name="sidePanelEnabled"></a>

## sidePanelEnabled(value)
Setter for the side panel enabled property. It toggles the side panel visibility based on the value.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The new value for the side panel enabled property. |

<a name="sidebarAvailable"></a>

## sidebarAvailable() -- <code>Boolean</code>
Getter for the sidebar available property.

**Kind**: global function  
**Returns**: <code>Boolean</code> - The current value of the sidebar available property.  
<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="disconnectedCallback"></a>

## disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: global function  
<a name="handleSidebarChannel"></a>

## handleSidebarChannel()
Lifecycle method called when component gets disconnected from DOM. It unsubscribes from the platform event channel.

**Kind**: global function  
<a name="wiredMessages"></a>

## wiredMessages() -- <code>Promise.&lt;void&gt;</code>
Lifecycle method called when component gets disconnected from DOM. It unsubscribes from the platform event channel.

**Kind**: global function  
**Wire**:   
<a name="handleLoadMessages"></a>

## handleLoadMessages(event)
Handles the load messages event and loads the messages for the selected person.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the message ID. |

<a name="subscribeToPlatformEvent"></a>

## subscribeToPlatformEvent()
Subscribes to a platform event channel to listen for events.

**Kind**: global function  
<a name="unsubscribeFromPlatformEvent"></a>

## unsubscribeFromPlatformEvent()
Unsubscribes from the platform event channel to stop listening for events.

**Kind**: global function  
<a name="handleSMSNotification"></a>

## handleSMSNotification(message)
Handles the notification of a received SMS message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>Object</code> | The message object containing the notification details. |

<a name="handleHideMessageSpinner"></a>

## handleHideMessageSpinner() -- <code>void</code>
Hides the message spinner in the PhoneSidebarTextMessages component.

**Kind**: global function  
<a name="handleRefreshMessagesAfterReceive"></a>

## handleRefreshMessagesAfterReceive(sender)
Refreshes the messages list after a new message is received.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| sender | <code>String</code> | The phone number of the message sender. |

<a name="handleFetchMessages"></a>

## handleFetchMessages(fetchFresh) -- <code>Promise.&lt;void&gt;</code>
Refreshes the messages list.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| fetchFresh | <code>Boolean</code> | The flag to fetch fresh messages. |

<a name="handleRefreshMessagesAfterSent"></a>

## handleRefreshMessagesAfterSent(recordId, phone)
Refreshes the messages list after a new message is sent.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| recordId | <code>String</code> | The ID of the message record. |
| phone | <code>String</code> | The phone number of the message receiver. |

<a name="handleMessageSent"></a>

## handleMessageSent(event)
Handles the message sent event and refreshes the messages list.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the message sent details. |

<a name="handleChildCmpConnected"></a>

## handleChildCmpConnected(event)
Updates the current component reference when a child component is connected.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the child component's reference. |

<a name="handleChildCmpDisconnected"></a>

## handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="sidebarClass"></a>

## sidebarClass() -- <code>String</code>
Getter for the sidebar class based on the visibility of the main section.

**Kind**: global function  
**Returns**: <code>String</code> - The sidebar class based on the visibility of the main section.  
<a name="handleToggleSideBar"></a>

## handleToggleSideBar() -- <code>void</code>
Toggles the visibility of the main section and updates the sidebar icon.

**Kind**: global function  
<a name="handleChangeSubpage"></a>

## handleChangeSubpage(event)
Handles the subpage change event and updates the selected subpage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the new subpage name. |

<a name="handleSubpageSelect"></a>

## handleSubpageSelect(event)
Handles the subpage select event and updates the selected subpage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the new subpage name. |

<a name="showTextMessages"></a>

## showTextMessages() -- <code>Boolean</code>
Getter for the text messages visibility based on the selected subpage.

**Kind**: global function  
**Returns**: <code>Boolean</code> - The visibility of the text messages section.  
<a name="showTranscript"></a>

## showTranscript() -- <code>Boolean</code>
Getter for the transcript visibility based on the selected subpage.

**Kind**: global function  
**Returns**: <code>Boolean</code> - The visibility of the transcript section.  
<a name="showNextBestAction"></a>

## showNextBestAction() -- <code>Boolean</code>
Getter for the next best action visibility based on the selected subpage.

**Kind**: global function  
**Returns**: <code>Boolean</code> - The visibility of the next best action section.  
<a name="showSurveysSection"></a>

## showSurveysSection() -- <code>Boolean</code>
Getter for the surveys visibility based on the selected subpage.

**Kind**: global function  
**Returns**: <code>Boolean</code> - The visibility of the surveys section.  
<a name="handleAddPhoneToList"></a>

## handleAddPhoneToList()
Handles the back to results event and updates the selected subpage.

**Kind**: global function  
<a name="prepareTextMessageReceiver"></a>

## prepareTextMessageReceiver(data)
Prepares the person data to be added to the receivers list.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | The person data to be added to the receivers list. |

<a name="addToReceivers"></a>

## addToReceivers(data)
Adds a person to the receivers list.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | The person data to be added to the receivers list. |

<a name="sendTextCampaign"></a>

## sendTextCampaign(data)
Sends a text campaign to the selected person.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | The person data to send the text campaign to. |

<a name="handleAssignPerson"></a>

## handleAssignPerson()
Handles the back to results event and updates the selected subpage.

**Kind**: global function  
<a name="handleCloseTextWindow"></a>

## handleCloseTextWindow()
Handles the back to results event and updates the selected subpage.

**Kind**: global function  
<a name="handlePersonSelect"></a>

## handlePersonSelect()
Handles the back to results event and updates the selected subpage.

**Kind**: global function  
<a name="handleCallPerson"></a>

## handleCallPerson()
Handles call person event.

**Kind**: global function  
<a name="handleMessageSend"></a>

## handleMessageSend()
Handles message send event.

**Kind**: global function  
<a name="selectedSubpage"></a>

## selectedSubpage() -- <code>String</code>
Determines which subpage is currently selected.

**Kind**: global function  
**Returns**: <code>String</code> - The name of the selected subpage.  
<a name="selectedSubpage"></a>

## selectedSubpage(value)
Setter for the _selectedSubpage value.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new _selectedSubpage object. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="smsFeatureAvailable"></a>

## smsFeatureAvailable() -- <code>Boolean</code>
Getter that determines if the Two Way SMS Feature is enabled.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Returns true if the user has access the feature.  
<a name="getDisabledFeature"></a>

## getDisabledFeature() -- <code>Boolean</code>
Dummy method to return false for features that are not yet ready.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Returns false.  
<a name="textMessagesButtonClass"></a>

## textMessagesButtonClass() -- <code>String</code>
Determines the class for the 'Text Messages' button.

**Kind**: global function  
**Returns**: <code>String</code> - The class for the 'Text Messages' button  
<a name="transcriptButtonClass"></a>

## transcriptButtonClass() -- <code>String</code>
Determines the class for the 'Transcript' button.

**Kind**: global function  
**Returns**: <code>String</code> - The class for the 'Transcript' button  
<a name="nextBestActionClass"></a>

## nextBestActionClass() -- <code>String</code>
Determines the class for the 'Next Best Action' button.

**Kind**: global function  
**Returns**: <code>String</code> - The class for the 'Next Best Action' button  
<a name="otherSectionClass"></a>

## otherSectionClass() -- <code>String</code>
Determines the class for the 'Surveys' button.

**Kind**: global function  
**Returns**: <code>String</code> - The class for the 'Surveys' button  
<a name="handleClick"></a>

## handleClick() -- <code>String</code>
Determines the class for the 'Settings' button.

**Kind**: global function  
**Returns**: <code>String</code> - The class for the 'Settings' button  
<a name="appSettings"></a>

## appSettings() -- <code>Object</code>
Getter for the app settings.

**Kind**: global function  
**Returns**: <code>Object</code> - The current app settings.  
<a name="appSettings"></a>

## appSettings(value)
Setter for the app settings.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new app settings. |

<a name="userData"></a>

## userData() -- <code>Object</code>
Getter for the user data.

**Kind**: global function  
**Returns**: <code>Object</code> - The current user data.  
<a name="userData"></a>

## userData(value)
Setter for the user data.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="textMessagesConfigurated"></a>

## textMessagesConfigurated() -- <code>Boolean</code>
Getter for the text message configuration.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the text message provider is configured.  
<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="disconnectedCallback"></a>

## disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: global function  
<a name="selectedPerson"></a>

## selectedPerson()
Handles selecting a person from the list.

**Kind**: global function  
<a name="selectedPerson"></a>

## selectedPerson(value)
Setter for the selected person.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The selected person object. |

<a name="receivers"></a>

## receivers()
Getter for the list of receivers.

**Kind**: global function  
<a name="receivers"></a>

## receivers(value)
Setter for the list of receivers.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The list of receivers. |

<a name="handleMessageSent"></a>

## handleMessageSent(event)
Handles the event to show the spinner.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the spinner details. |

<a name="handleChildCmpConnected"></a>

## handleChildCmpConnected(event)
Updates the current component reference when a child component is connected.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the child component's reference. |

<a name="handleChildCmpDisconnected"></a>

## handleChildCmpDisconnected(event)
Handles the disconnection of child components, setting the property to undefined.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handlePersonSelect"></a>

## handlePersonSelect(event) -- <code>void</code>
Handles person selection.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object |

<a name="handleLoadMessages"></a>

## handleLoadMessages(event) -- <code>void</code>
Handles the load more messages event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="hideMessageSpinner"></a>

## hideMessageSpinner()
Handles the event to show the spinner.

**Kind**: global function  
<a name="handleCallPerson"></a>

## handleCallPerson()
Handles calling a person.

**Kind**: global function  
<a name="handleCloseTextWindow"></a>

## handleCloseTextWindow()
Handles sending a text message to a person.

**Kind**: global function  
<a name="handleAddPhoneToList"></a>

## handleAddPhoneToList()
Handles sending a text message to a person.

**Kind**: global function  
<a name="receivers"></a>

## receivers() -- <code>Array</code>
Getter for the list of receivers.

**Kind**: global function  
**Returns**: <code>Array</code> - An array of receivers.  
<a name="receivers"></a>

## receivers(value)
Setter for the list of receivers.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Array</code> | The list of receivers. |

<a name="selectedPerson"></a>

## selectedPerson() -- <code>Object</code>
Getter for the selected person.

**Kind**: global function  
**Returns**: <code>Object</code> - The selected person.  
<a name="selectedPerson"></a>

## selectedPerson(value)
Setter for the selected person.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The selected person. |

<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="disconnectedCallback"></a>

## disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: global function  
<a name="handlePersonClick"></a>

## handlePersonClick(event)
Handles the person click event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object |

<a name="getPersonItemClass"></a>

## getPersonItemClass(messageId) -- <code>String</code>
Determines the class for the person item.

**Kind**: global function  
**Returns**: <code>String</code> - The class for the person item.  

| Param | Type | Description |
| --- | --- | --- |
| messageId | <code>String</code> | The message ID. |

<a name="isAdmin"></a>

## isAdmin() -- <code>Boolean</code>
Getter for the admin status.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the user is an admin, false otherwise.  
<a name="isAdmin"></a>

## isAdmin(value)
Setter for the admin status.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Boolean</code> | The new admin status. |

<a name="userData"></a>

## userData() -- <code>Object</code>
Getter for the user data.

**Kind**: global function  
**Returns**: <code>Object</code> - The current user data.  
<a name="userData"></a>

## userData(value)
Setter for the user data.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="appSettings"></a>

## appSettings() -- <code>Object</code>
Getter for the application settings.

**Kind**: global function  
**Returns**: <code>Object</code> - The current application settings.  
<a name="appSettings"></a>

## appSettings(value)
Setter for the application settings, updates call results based on the new settings.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new application settings. |

<a name="decryptionKeyAvailable"></a>

## decryptionKeyAvailable() -- <code>Boolean</code>
Getter for the decryption key field aviablity.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the decryption key field should be shown, false otherwise.  
<a name="smsTwoWayFeatureAvailable"></a>

## smsTwoWayFeatureAvailable() -- <code>Boolean</code>
Getter that determines if the user should see two way text messages settings.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Returns true if the user has access to text two way messages settings due to feature availability.  
<a name="handleSetValueForSelect"></a>

## handleSetValueForSelect() -- <code>void</code>
Handles the change event for the input fields.

**Kind**: global function  
<a name="textMessageProvider"></a>

## textMessageProvider() -- <code>Object</code>
Getter for the text messages providers list.

**Kind**: global function  
**Returns**: <code>Object</code> - The current text messages providers list.  
<a name="textMessageProvider"></a>

## textMessageProvider(value)
Setter for the text messages providers list.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new text messages providers list. |

<a name="isProviderSelected"></a>

## isProviderSelected() -- <code>Boolean</code>
Getter for the provider selected status.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if a provider is selected, false otherwise.  
<a name="handleProviderChange"></a>

## handleProviderChange(event)
Event handler for when the object type dropdown value changes. Clears and updates input fields based on the selected object type.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object from the dropdown. |

<a name="handleUpdateInputs"></a>

## handleUpdateInputs(providerName)
Updates the input fields based on the selected provider.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| providerName | <code>String</code> | The name of the selected provider |

<a name="handleChange"></a>

## handleChange(event)
Handles the change event for the input fields.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="handleChangePhone"></a>

## handleChangePhone(event)
Handles the change event for the phone input field.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="showUserToken"></a>

## showUserToken() -- <code>Boolean</code>
Getter to determine if user token field should be displayed

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if VoIPstudio is selected, false otherwise  
<a name="showApiCredentials"></a>

## showApiCredentials() -- <code>Boolean</code>
Getter to determine if API credentials should be displayed

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if a provider other than VoIPstudio is selected  
<a name="saveSettings"></a>

## saveSettings(event) -- <code>void</code>
Handles the click event for the save button.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="saveTextMessageSettings"></a>

## saveTextMessageSettings()
Handles the click event for the save button.

**Kind**: global function  
<a name="saveGlobalSettings"></a>

## saveGlobalSettings()
Saves the current settings by storing the selected objects and dispatches a close event.

**Kind**: global function  
<a name="handleInformParentTextMessagesSettings"></a>

## handleInformParentTextMessagesSettings()
Dispatches an event to update parent component settings with the current text message settings.

**Kind**: global function  
<a name="handleUpdateParentSettings"></a>

## handleUpdateParentSettings()
Dispatches an event to update parent component settings with the current application settings.

**Kind**: global function  
<a name="handleUpdatePhone"></a>

## handleUpdatePhone(event)
Handles the click event for the cancel button.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="close"></a>

## close()
Dispatches a close event to signal that the component should be closed.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

<a name="userData"></a>

## userData() -- <code>Object</code>
Getter for the user data.

**Kind**: global function  
**Returns**: <code>Object</code> - The current user data.  
<a name="userData"></a>

## userData(value)
Setter for the user data.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new user data. |

<a name="playCookie"></a>

## playCookie() -- <code>String</code>
Getter for the playCookie property.

**Kind**: global function  
**Returns**: <code>String</code> - The playCookie property.  
<a name="playCookie"></a>

## playCookie(value)
Setter for the playCookie property.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>String</code> | The new playCookie value. |

<a name="playsessionId"></a>

## playsessionId() -- <code>String</code>
Getter for the playsessionId property.

**Kind**: global function  
**Returns**: <code>String</code> - The playsessionId property.  
<a name="playsessionId"></a>

## playsessionId(value)
Setter for the playsessionId property.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>String</code> | The new playsessionId value. |

<a name="showCallButton"></a>

## showCallButton() -- <code>Boolean</code>
Getter for the showCallButton property.

**Kind**: global function  
**Returns**: <code>Boolean</code> - True if the phone number is not empty.  
<a name="messages"></a>

## messages() -- <code>Array</code>
Getter for the messages property.

**Kind**: global function  
**Returns**: <code>Array</code> - The messages property.  
<a name="objectIconUrl"></a>

## objectIconUrl() -- <code>String</code>
Getter for the userIconUrl property.

**Kind**: global function  
**Returns**: <code>String</code> - The userIconUrl property.  
<a name="messages"></a>

## messages(value)
Setter for the messages property.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Array</code> | The new messages value. |

<a name="selectedPerson"></a>

## selectedPerson() -- <code>Object</code>
Getter for the selectedPerson property.

**Kind**: global function  
**Returns**: <code>Object</code> - The selectedPerson property.  
<a name="selectedPerson"></a>

## selectedPerson(value)
Setter for the selectedPerson property.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | The new selectedPerson value. |

<a name="smsTwoWayFeatureAvailable"></a>

## smsTwoWayFeatureAvailable() -- <code>Boolean</code>
Getter that determines if the user should see two way text messages.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Returns true if the user has access to text two way messages due to feature availability.  
<a name="scrollToBottom"></a>

## scrollToBottom()
Scrolls to the bottom of the message history area.

**Kind**: global function  
<a name="connectedCallback"></a>

## connectedCallback()
Lifecycle hook that gets called when the component is inserted into the DOM.

**Kind**: global function  
<a name="disconnectedCallback"></a>

## disconnectedCallback()
This method is triggered when the component is removed from the DOM.

**Kind**: global function  
<a name="handlePhoneNumberChange"></a>

## handlePhoneNumberChange(event)
Handles the phone number change event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The phone number change event. |

<a name="handleAddPhoneToList"></a>

## handleAddPhoneToList()
Handles the add phone to list event.

**Kind**: global function  
<a name="charactersLeft"></a>

## charactersLeft() -- <code>String</code>
Handles the character left counter.

**Kind**: global function  
**Returns**: <code>String</code> - The new message text.  
<a name="handleOnChangeText"></a>

## handleOnChangeText(event)
Handles the message text change event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The message text change event. |

<a name="messageInputValue"></a>

## messageInputValue() -- <code>String</code>
Getter for the messageInputValue property.

**Kind**: global function  
**Returns**: <code>String</code> - The messageInputValue property.  
<a name="handleNameClick"></a>

## handleNameClick()
Handles the name click event.

**Kind**: global function  
<a name="handleSendMessage"></a>

## handleSendMessage(data)
Handles the send message event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | The data object. |

<a name="handleLoadMessages"></a>

## handleLoadMessages() -- <code>void</code>
Handles the load more messages event.

**Kind**: global function  
<a name="handleSendSingleMessage"></a>

## handleSendSingleMessage()
Sends a single message.

**Kind**: global function  
<a name="fetchFreshPersonDetailsBeforeSent"></a>

## fetchFreshPersonDetailsBeforeSent(recordId) -- <code>void</code>
Fetches fresh person details before sending the message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| recordId | <code>String</code> | The record ID of the person. |

<a name="handleSendMessagesToCampaign"></a>

## handleSendMessagesToCampaign()
Sends a message to a campaign.

**Kind**: global function  
<a name="handleUpdateCampaignMessages"></a>

## handleUpdateCampaignMessages()
Updates the message history and task for a campaign.

**Kind**: global function  
<a name="fetchCampaignMembers"></a>

## fetchCampaignMembers(campaignId) -- <code>Promise</code>
Fetches the campaign members.

**Kind**: global function  
**Returns**: <code>Promise</code> - A promise that resolves with the fetched campaign members.  

| Param | Type | Description |
| --- | --- | --- |
| campaignId | <code>String</code> | The campaign ID. |

<a name="fetchQuickCampaignById"></a>

## fetchQuickCampaignById(campaignId) -- <code>Promise</code>
Fetches the quick campaign associated with the selected campaign.

**Kind**: global function  
**Returns**: <code>Promise</code> - A promise that resolves with the fetched quick campaign.  

| Param | Type | Description |
| --- | --- | --- |
| campaignId | <code>String</code> | The ID of the campaign. |

<a name="sendAndUpdateMessages"></a>

## sendAndUpdateMessages(payload)
Updates the message history and task.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| payload | <code>Object</code> | The SMS message payload |

<a name="handleInformParent"></a>

## handleInformParent(cookie, sessionId, refreshImmediately)
Informs the parent component that a message has been sent.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| cookie | <code>String</code> | The cookie. |
| sessionId | <code>String</code> | The session ID. |
| refreshImmediately | <code>Boolean</code> | True if the parent should refresh immediately |

<a name="handleTimestampClick"></a>

## handleTimestampClick(event) -- <code>void</code>
Handles the timestamp click event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The timestamp click event. |

<a name="startSendingSpinnerTimeout"></a>

## startSendingSpinnerTimeout()
Sets a timeout to hide the sending spinner after 30 seconds

**Kind**: global function  
<a name="startMessageSpinnerTimeout"></a>

## startMessageSpinnerTimeout()
Sets a timeout to hide the message spinner after 30 seconds

**Kind**: global function  
<a name="hideSendingSpinner"></a>

## hideSendingSpinner()
Handles hiding the sending spinner.

**Kind**: global function  
<a name="hideMessageSpinner"></a>

## hideMessageSpinner()
Handles hiding the message spinner.

**Kind**: global function  
<a name="handleCloseWindow"></a>

## handleCloseWindow()
Handles the close window

**Kind**: global function  
<a name="handleCallClick"></a>

## handleCallClick()
Handles the call click event.

**Kind**: global function  
<a name="showError"></a>

## showError(message)
Handles the error.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The error message. |

<a name="handleKeyDownMessenger"></a>

## handleKeyDownMessenger(event)
Handles the key down event.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The key down event. |

<a name="handleKeyDownStartTextMsgFromInput"></a>

## handleKeyDownStartTextMsgFromInput(event)
Handles the key down event for starting conversation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The key down event. |

<a name="handleKeyDownStartTextMsgFromNumber"></a>

## handleKeyDownStartTextMsgFromNumber(event)
Handles the key down event for starting conversation.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The key down event. |

<a name="isToAddPopulated"></a>

## isToAddPopulated() -- <code>Boolean</code>
Getter that returns true if toAdd is populated.

**Kind**: global function  
**Returns**: <code>Boolean</code> - - True if toAdd is populated.  
<a name="isToRemovePopulated"></a>

## isToRemovePopulated() -- <code>Boolean</code>
Getter that returns true if toRemove is populated.

**Kind**: global function  
**Returns**: <code>Boolean</code> - - True if toRemove is populated.  
<a name="handleConfirm"></a>

## handleConfirm() -- <code>void</code>
Dispatches a 'confirm' event to notify parent components or listeners.

**Kind**: global function  
<a name="handleClose"></a>

## handleClose()
Dispatches a 'close' event to notify parent components or listeners.

**Kind**: global function  
<a name="prepareStartAnimation"></a>

## prepareStartAnimation(event)
Starts the animation on the given element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event containing the current target to animate. |

<a name="prepareStopAnimation"></a>

## prepareStopAnimation(event)
Prepares the stop animation for the given event target.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event object. |

