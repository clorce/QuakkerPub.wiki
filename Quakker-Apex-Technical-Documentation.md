# Reference Guide

## Quakker

### ApiInboundService

This class is used to connect to the SOAP API and process the inbound
message.

### AuthResponseWrapper

Wrapper class for authorization response.

### Constants

Used to store call center system constants for apex code.

### CreateTaskQueueable

This class is used to create a queueable job to update text history.

### CustomLookupController

Controller class that provides custom lookup functionality for various
Salesforce objects.

### CustomLookupSearchWrapper

Wrapper class to hold the parameters for the custom lookup search.

### NotificationController

This class is used to send custom notifications to the specified
recipients.

### PhoneAppController

Controller class for the whole PhoneApp component and childs

### QuakkerContainerController

QuakkerContainer Aura Component controller class.

### QuakkerContainerTestUtils

Utility class for testing QuakkerContainer

### QuakkerTestDataFactory

Controller class for the whole PhoneApp component and childs

### RecordWrapper

Wrapper class for single record.

### SettingsController

Controller class for the Quakker app settings component. Handles the
retrieval and saving of app settings.

### SingleTextMessageWrapper

Wrapper class for single text messages.

### TextMessageBulkInvocable

Invocable method for sending bulk text messages.

### TextMessageController

This class is used to handle text messages processing and history.

### TextMessageEventHandler

This class is used to handle text messages processing and history.

### TextMessageHttpCalloutMock

Test class for TextMessageHttpCalloutMock

### TextMessageProviderD

Text message provider for sending text messages using the Callex SMS web
service.

### TextMessageProviderFactory

Factory class for text message providers.

### TextMessageProviderInterface

Interface for text message providers.

### TextMessageProviderP

Text message provider for sending text messages using Play web service.

### TextMessageProviderV

Text message provider for sending text messages using VoIPstudio REST
API.

### TextMessagesBulkSender

This class is used to send text messages using the SOAP API.

### TextMessageService

Service class for text messages.

### TextMessageSingleInvocable

Invocable method for sending a single SMS message.

### TextMessageTestUtils

Utility class for creating test data for Text Message related tests

### TextMessageWrapper

Wrapper class for text messages.

### UserDetailsController

Controller class that provides user details for Lightning components.

### Utils

Utility class for apex classes

### VoipstudioIntegrationController

Controller class that creates a trial account in VoipStudio and manages
user credentials.

### VoipStudioQueuable

Queueable class for handling VoipStudio user operations such as saving
user data

### VoipStudioResponseWrapper

Wrapper class for VoipStudio API responses.

# ApiInboundService Class

`RESTRESOURCE`

This class is used to connect to the SOAP API and process the inbound
message.

**Group** Quakker

**Author** katnyb

**Date** 23-07-2024

## Namespace

quakker

## Methods

### `handleInboundSms()`

`HTTPPOST`

Processes inbound SMS messages

#### Signature

``` apex
global static void handleInboundSms()
```

#### Return Type

**void**

------------------------------------------------------------------------

### `handleError(res, e)`

`TESTVISIBLE`

Handles errors and sets the appropriate response

#### Signature

``` apex
private static void handleError(RestResponse res, Exception e)
```

#### Parameters

  Name   Type           Description
  ------ -------------- -----------------------------
  res    RestResponse   The RestResponse to update
  e      Exception      The exception that occurred

#### Return Type

**void**

# AuthResponseWrapper Class

Wrapper class for authorization response.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Fields

### `token`

`AURAENABLED`

#### Signature

``` apex
public token
```

#### Type

String

------------------------------------------------------------------------

### `cookie`

`AURAENABLED`

#### Signature

``` apex
public cookie
```

#### Type

String

------------------------------------------------------------------------

### `sessionId`

`AURAENABLED`

#### Signature

``` apex
public sessionId
```

#### Type

String

------------------------------------------------------------------------

### `endpoint`

`AURAENABLED`

#### Signature

``` apex
public endpoint
```

#### Type

String

------------------------------------------------------------------------

### `errorMessage`

#### Signature

``` apex
public errorMessage
```

#### Type

String

# Constants Class

Used to store call center system constants for apex code.

**Group** Quakker

**Author** katnyb

**Date** 14-04-2023

## Namespace

quakker

## Fields

### `OBJECT_NAME_OPPORTUNITY`

#### Signature

``` apex
public static final OBJECT_NAME_OPPORTUNITY
```

#### Type

String

------------------------------------------------------------------------

### `OBJECT_NAME_CASE`

#### Signature

``` apex
public static final OBJECT_NAME_CASE
```

#### Type

String

------------------------------------------------------------------------

### `OBJECT_NAME_CAMPAIGN`

#### Signature

``` apex
public static final OBJECT_NAME_CAMPAIGN
```

#### Type

String

------------------------------------------------------------------------

### `OBJECT_NAME_QUICK_CAMPAIGN`

#### Signature

``` apex
public static final OBJECT_NAME_QUICK_CAMPAIGN
```

#### Type

String

------------------------------------------------------------------------

### `OBJECT_NAME_TASK`

#### Signature

``` apex
public static final OBJECT_NAME_TASK
```

#### Type

String

------------------------------------------------------------------------

### `TASK_STATUS_OPEN`

#### Signature

``` apex
public static final TASK_STATUS_OPEN
```

#### Type

String

------------------------------------------------------------------------

### `TASK_STATUS_COMPLETED`

#### Signature

``` apex
public static final TASK_STATUS_COMPLETED
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_PRIVATE_TEXT_CONVERSATION`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_PRIVATE_TEXT_CONVERSATION
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_PRIVATE_TEXT_INBOUND`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_PRIVATE_TEXT_INBOUND
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_PRIVATE_TEXT_OUTBOUND`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_PRIVATE_TEXT_OUTBOUND
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_CAMPAIGN_MESSAGE`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_CAMPAIGN_MESSAGE
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_INCOMING_CALL`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_INCOMING_CALL
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_OUTGOING_CALL`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_OUTGOING_CALL
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_MISSED_CALL`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_MISSED_CALL
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_FAILED_CALL`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_FAILED_CALL
```

#### Type

String

------------------------------------------------------------------------

### `TASK_QUAKKER_TYPE_TO_DO_TASK`

#### Signature

``` apex
public static final TASK_QUAKKER_TYPE_TO_DO_TASK
```

#### Type

String

------------------------------------------------------------------------

### `TEXT_MESSAGE_DIRECTION_INBOUND`

#### Signature

``` apex
public static final TEXT_MESSAGE_DIRECTION_INBOUND
```

#### Type

String

------------------------------------------------------------------------

### `TEXT_MESSAGE_DIRECTION_OUTBOUND`

#### Signature

``` apex
public static final TEXT_MESSAGE_DIRECTION_OUTBOUND
```

#### Type

String

------------------------------------------------------------------------

### `ICON_NAME_CONTACT`

#### Signature

``` apex
public static final ICON_NAME_CONTACT
```

#### Type

String

------------------------------------------------------------------------

### `ICON_NAME_ACCOUNT`

#### Signature

``` apex
public static final ICON_NAME_ACCOUNT
```

#### Type

String

------------------------------------------------------------------------

### `ICON_NAME_LEAD`

#### Signature

``` apex
public static final ICON_NAME_LEAD
```

#### Type

String

------------------------------------------------------------------------

### `DEFAULT_SELECTED_OBJECT`

#### Signature

``` apex
public static final DEFAULT_SELECTED_OBJECT
```

#### Type

String

------------------------------------------------------------------------

### `DEFAULT_CALL_RESULTS`

#### Signature

``` apex
public static final DEFAULT_CALL_RESULTS
```

#### Type

String

------------------------------------------------------------------------

### `QUAKKER_PERMISSION_SET_NAME`

#### Signature

``` apex
public static final QUAKKER_PERMISSION_SET_NAME
```

#### Type

String

------------------------------------------------------------------------

### `QUAKKER_ADMIN_PERMISSION_SET_NAME`

#### Signature

``` apex
public static final QUAKKER_ADMIN_PERMISSION_SET_NAME
```

#### Type

String

------------------------------------------------------------------------

### `QUAKKER_ADMIN_CUSTOM_PERMISSION_API_NAME`

#### Signature

``` apex
public static final QUAKKER_ADMIN_CUSTOM_PERMISSION_API_NAME
```

#### Type

String

# CreateTaskQueueable Class

This class is used to create a queueable job to update text history.

**Group** Quakker

**Author** katnyb

**Date** 23-07-2024

## Namespace

quakker

**Implements**

Queueable, Database.AllowsCallouts

## Fields

### `textMessageWrapper`

#### Signature

``` apex
private textMessageWrapper
```

#### Type

TextMessageWrapper

------------------------------------------------------------------------

### `accessLevel`

#### Signature

``` apex
private accessLevel
```

#### Type

System.AccessLevel

## Constructors

### `CreateTaskQueueable(textMessageWrapper, accessLevel)`

Constructor to initialize the queueable with the text message wrapper.

#### Signature

``` apex
public CreateTaskQueueable(TextMessageWrapper textMessageWrapper, System.AccessLevel accessLevel)
```

#### Parameters

  ------------------------------------------------------------------------------
  Name                 Type                 Description
  -------------------- -------------------- ------------------------------------
  textMessageWrapper   TextMessageWrapper   The wrapper object containing text
                                            message details.

  accessLevel          System.AccessLevel   
  ------------------------------------------------------------------------------

## Methods

### `execute(context)`

Executes the asynchronous job to update text history.

#### Signature

``` apex
public void execute(QueueableContext context)
```

#### Parameters

  Name      Type               Description
  --------- ------------------ ------------------------
  context   QueueableContext   The Queueable context.

#### Return Type

**void**

# CustomLookupController Class

Controller class that provides custom lookup functionality for various
Salesforce objects.

**Group** Quakker

**Author** katnyb

**Date** 13-03-2024

## Namespace

quakker

## Fields

### `specialIconNames`

#### Signature

``` apex
private static specialIconNames
```

#### Type

Map\<String,String\>

------------------------------------------------------------------------

### `specialNameFields`

#### Signature

``` apex
private static specialNameFields
```

#### Type

Map\<String,String\>

------------------------------------------------------------------------

### `objectsWithContactIdField`

#### Signature

``` apex
private static objectsWithContactIdField
```

#### Type

List\<String\>

------------------------------------------------------------------------

### `allowedFields`

#### Signature

``` apex
private static allowedFields
```

#### Type

Set\<String\>

------------------------------------------------------------------------

### `allowedCustomFilter`

#### Signature

``` apex
private static allowedCustomFilter
```

#### Type

Set\<String\>

------------------------------------------------------------------------

### `allowCreateNewObjList`

#### Signature

``` apex
private static allowCreateNewObjList
```

#### Type

Set\<String\>

## Methods

### `getIconName(objApiName)`

Returns the icon name for a given object API name.

#### Signature

``` apex
private static String getIconName(String objApiName)
```

#### Parameters

  Name         Type     Description
  ------------ -------- ----------------------------
  objApiName   String   The API name of the object

#### Return Type

**String**

The full icon name with \'standard:\' prefix.

------------------------------------------------------------------------

### `getNameField(objApiName)`

Determines the name field for a given object API name.

#### Signature

``` apex
private static String getNameField(String objApiName)
```

#### Parameters

  Name         Type     Description
  ------------ -------- ----------------------------
  objApiName   String   The API name of the object

#### Return Type

**String**

The name of the field to be used as the object\'s name field.

------------------------------------------------------------------------

### `getObjectInfo(objectNames)`

`AURAENABLED`

Retrieves information about objects specified by their API names.

#### Signature

``` apex
public static List<ObjectWrapper> getObjectInfo(List<String> objectNames)
```

#### Parameters

  Name          Type             Description
  ------------- ---------------- ----------------------------
  objectNames   List\<String\>   A list of object API names

#### Return Type

**List\<ObjectWrapper\>**

A list of ObjectWrapper instances containing object information.

------------------------------------------------------------------------

### `fetchRecords(inputWrapper)`

`AURAENABLED`

Fetches records based on the specified search criteria encapsulated by
the input wrapper.

#### Signature

``` apex
public static List<ResultWrapper> fetchRecords(CustomLookupSearchWrapper inputWrapper)
```

#### Parameters

  ----------------------------------------------------------------------------------
  Name              Type                        Description
  ----------------- --------------------------- ------------------------------------
  inputWrapper      CustomLookupSearchWrapper   An instance of
                                                CustomLookupSearchWrapper containing
                                                search criteria.

  ----------------------------------------------------------------------------------

#### Return Type

**List\<ResultWrapper\>**

A list of ResultWrapper instances containing search results.

------------------------------------------------------------------------

### `validateField(fieldName, objType)`

Validates a field name to ensure it is accessible and allowed for
querying.

#### Signature

``` apex
private static String validateField(String fieldName, SObjectType objType)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  fieldName         String            The field name to validate.

  objType           SObjectType       The SObjectType instance for the
                                      object being queried.
  ------------------------------------------------------------------------

#### Return Type

**String**

The validated field name if it is allowed and accessible.

------------------------------------------------------------------------

### `validateCustomFilter(customFilter)`

Validates a custom filter string to ensure it is allowed.

#### Signature

``` apex
private static String validateCustomFilter(String customFilter)
```

#### Parameters

  Name           Type     Description
  -------------- -------- ---------------------------------------
  customFilter   String   The custom filter string to validate.

#### Return Type

**String**

The validated custom filter string if it is allowed.

------------------------------------------------------------------------

### `getPicklistValues(objectName, fieldName)`

`AURAENABLED`

Retrieves the picklist values for a specified field on a given object.
This method ensures that only accessible and valid fields are processed
to avoid access issues.

#### Signature

``` apex
public static List<String> getPicklistValues(String objectName, String fieldName)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  objectName        String            The API name of the Salesforce
                                      object.

  fieldName         String            The field name for which picklist
                                      values are requested.
  ------------------------------------------------------------------------

#### Return Type

**List\<String\>**

A list of label strings representing the picklist values for the
specified field.

## Classes

### ResultWrapper Class

#### Properties

##### `mainField`

`AURAENABLED`

###### Signature

``` apex
public mainField
```

###### Type

String

------------------------------------------------------------------------

##### `additionalField`

`AURAENABLED`

###### Signature

``` apex
public additionalField
```

###### Type

String

------------------------------------------------------------------------

##### `id`

`AURAENABLED`

###### Signature

``` apex
public id
```

###### Type

String

### ObjectWrapper Class

#### Properties

##### `objectApiName`

`AURAENABLED`

###### Signature

``` apex
public objectApiName
```

###### Type

String

------------------------------------------------------------------------

##### `label`

`AURAENABLED`

###### Signature

``` apex
public label
```

###### Type

String

------------------------------------------------------------------------

##### `nameField`

`AURAENABLED`

###### Signature

``` apex
public nameField
```

###### Type

String

------------------------------------------------------------------------

##### `icon`

`AURAENABLED`

###### Signature

``` apex
public icon
```

###### Type

String

------------------------------------------------------------------------

##### `disabled`

`AURAENABLED`

###### Signature

``` apex
public disabled
```

###### Type

Boolean

------------------------------------------------------------------------

##### `allowCreateNew`

`AURAENABLED`

###### Signature

``` apex
public allowCreateNew
```

###### Type

Boolean

# CustomLookupSearchWrapper Class

Wrapper class to hold the parameters for the custom lookup search.

**Group** Quakker

**Author** katnyb

**Date** 10-10-2023

## Namespace

quakker

## Properties

### `objectApiName`

`AURAENABLED`

#### Signature

``` apex
public objectApiName
```

#### Type

String

------------------------------------------------------------------------

### `nameField`

`AURAENABLED`

#### Signature

``` apex
public nameField
```

#### Type

String

------------------------------------------------------------------------

### `additionalField`

`AURAENABLED`

#### Signature

``` apex
public additionalField
```

#### Type

String

------------------------------------------------------------------------

### `searchString`

`AURAENABLED`

#### Signature

``` apex
public searchString
```

#### Type

String

------------------------------------------------------------------------

### `selectedRecordId`

`AURAENABLED`

#### Signature

``` apex
public selectedRecordId
```

#### Type

String

------------------------------------------------------------------------

### `fetchOnlyAssigned`

`AURAENABLED`

#### Signature

``` apex
public fetchOnlyAssigned
```

#### Type

Boolean

------------------------------------------------------------------------

### `callerId`

`AURAENABLED`

#### Signature

``` apex
public callerId
```

#### Type

String

------------------------------------------------------------------------

### `customFilter`

`AURAENABLED`

#### Signature

``` apex
public customFilter
```

#### Type

String

# NotificationController Class

This class is used to send custom notifications to the specified
recipients.

**Group** Quakker

**Author** katnyb

**Date** 12-08-2024

## Namespace

quakker

## Methods

### `sendNotificationsFuture(recipientsIds, targetsIds, title, body)`

`FUTURE`

Sends a custom notification to the specified recipients asynchronously.

#### Signature

``` apex
public static void sendNotificationsFuture(List<String> recipientsIds, List<String> targetsIds, String title, String body)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  recipientsIds     List\<String\>    The IDs of the recipients to send
                                      the notification to.

  targetsIds        List\<String\>    The IDs of the records to target
                                      with the notification.

  title             String            The title of the notification.

  body              String            The body of the notification.
  ------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `sendNotifications(recipientsIds, targetsIds, title, body)`

`AURAENABLED`

Sends a custom notification to the specified recipients.

#### Signature

``` apex
public static void sendNotifications(List<String> recipientsIds, List<String> targetsIds, String title, String body)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  recipientsIds     List\<String\>    The IDs of the recipients to send
                                      the notification to.

  targetsIds        List\<String\>    The IDs of the records to target
                                      with the notification.

  title             String            The title of the notification.

  body              String            The body of the notification.
  ------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `sendSingleNotification(recipientsIds, targetId, title, body, notificationTypeId)`

Sends a single custom notification to the specified recipients.

#### Signature

``` apex
private static void sendSingleNotification(List<String> recipientsIds, String targetId, String title, String body, String notificationTypeId)
```

#### Parameters

  ---------------------------------------------------------------------------
  Name                 Type              Description
  -------------------- ----------------- ------------------------------------
  recipientsIds        List\<String\>    The IDs of the recipients to send
                                         the notification to.

  targetId             String            The ID of the record to target with
                                         the notification.

  title                String            The title of the notification.

  body                 String            The body of the notification.

  notificationTypeId   String            The ID of the notification type.
  ---------------------------------------------------------------------------

#### Return Type

**void**

# PhoneAppController Class

Controller class for the whole PhoneApp component and childs

**Group** Quakker

**Author** katnyb

**Date** 05-04-2023

## Namespace

quakker

## Methods

### `getUserData()`

`AURAENABLED`

Fetches userdata for the current user.

#### Signature

``` apex
public static UserWrapper getUserData()
```

#### Return Type

**UserWrapper**

Wrapper containing user data.

------------------------------------------------------------------------

### `handleUpdateUserLoginCredentials(userId, sipLogin, sipPassword, agentPhone)`

`AURAENABLED`

Updates the SIP login and password for the current user.

#### Signature

``` apex
public static void handleUpdateUserLoginCredentials(String userId, String sipLogin, String sipPassword, String agentPhone)
```

#### Parameters

  Name          Type     Description
  ------------- -------- --------------------------------
  userId        String   The ID of the user to update.
  sipLogin      String   The new SIP login to set.
  sipPassword   String   The new SIP password to set.
  agentPhone    String   The agent phone number to set.

#### Return Type

**void**

------------------------------------------------------------------------

### `getFieldLabels(fieldApiNames)`

`AURAENABLED`

Retrieves field labels for a list of field API names. Handles both
standard and custom fields.

#### Signature

``` apex
public static Map<String,String> getFieldLabels(List<String> fieldApiNames)
```

#### Parameters

  Name            Type             Description
  --------------- ---------------- --------------------------
  fieldApiNames   List\<String\>   List of field API names.

#### Return Type

**Map\<String,String\>**

Map of field API names to their labels.

------------------------------------------------------------------------

### `handleSearchPhoneNumber(fetchFresh, searchPhrase, lastContactId, lastLeadId, lastAccountId, searchLimit)`

`AURAENABLED`

Searches for phone numbers matching the provided search phrase across
Contacts, Leads, and Accounts.

#### Signature

``` apex
public static SearchNumberWrapper handleSearchPhoneNumber(Boolean fetchFresh, String searchPhrase, String lastContactId, String lastLeadId, String lastAccountId, Integer searchLimit)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  fetchFresh        Boolean           

  searchPhrase      String            The search phrase to look for in
                                      phone numbers.

  lastContactId     String            The last contact ID to start
                                      searching from, used for pagination.

  lastLeadId        String            The last lead ID to start searching
                                      from, used for pagination.

  lastAccountId     String            The last account ID to start
                                      searching from, used for pagination.

  searchLimit       Integer           
  ------------------------------------------------------------------------

#### Return Type

**SearchNumberWrapper**

SearchNumberWrapper containing the search results and last IDs for
Contacts, Leads, and Accounts.

------------------------------------------------------------------------

### `searchPhoneNumberFresh(searchPhrase, lastContactId, lastLeadId, lastAccountId, searchLimit)`

`AURAENABLED`

Performs a fresh search for phone numbers matching the provided search
phrase. Utilizes provided IDs for pagination.

#### Signature

``` apex
public static SearchNumberWrapper searchPhoneNumberFresh(String searchPhrase, String lastContactId, String lastLeadId, String lastAccountId, Integer searchLimit)
```

#### Parameters

  Name            Type      Description
  --------------- --------- ------------------------------------------
  searchPhrase    String    The search phrase for phone numbers.
  lastContactId   String    Last searched contact ID for pagination.
  lastLeadId      String    Last searched lead ID for pagination.
  lastAccountId   String    Last searched account ID for pagination.
  searchLimit     Integer   

#### Return Type

**SearchNumberWrapper**

Wrapper with search results and pagination details.

------------------------------------------------------------------------

### `searchPhoneNumberCached(searchPhrase, lastContactId, lastLeadId, lastAccountId, searchLimit)`

`AURAENABLED`

Retrieves cached search results for phone numbers based on the search
phrase. Uses provided IDs for pagination.

#### Signature

``` apex
public static SearchNumberWrapper searchPhoneNumberCached(String searchPhrase, String lastContactId, String lastLeadId, String lastAccountId, Integer searchLimit)
```

#### Parameters

  Name            Type      Description
  --------------- --------- ------------------------------------------
  searchPhrase    String    The search phrase for phone numbers.
  lastContactId   String    Last searched contact ID for pagination.
  lastLeadId      String    Last searched lead ID for pagination.
  lastAccountId   String    Last searched account ID for pagination.
  searchLimit     Integer   

#### Return Type

**SearchNumberWrapper**

Wrapper with cached search results and pagination details.

------------------------------------------------------------------------

### `prepareSearchPhrase(searchPhrase)`

Prepares the search phrase for querying by formatting and adding
wildcards. Removes leading \'+\' characters, reduces the length to a
manageable size, removes spaces, and inserts wildcard characters between
each character.

#### Signature

``` apex
private static String prepareSearchPhrase(String searchPhrase)
```

#### Parameters

  Name           Type     Description
  -------------- -------- -----------------------------------
  searchPhrase   String   The original search phrase input.

#### Return Type

**String**

A formatted search string ready for use in SOQL LIKE queries.

------------------------------------------------------------------------

### `searchPhoneNumber(searchPhrase, lastContactId, lastLeadId, lastAccountId, searchLimit)`

`AURAENABLED`

Core method to search for phone numbers across Contacts, Leads, and
Accounts. Applies search criteria and pagination.

#### Signature

``` apex
public static SearchNumberWrapper searchPhoneNumber(String searchPhrase, String lastContactId, String lastLeadId, String lastAccountId, Integer searchLimit)
```

#### Parameters

  Name            Type      Description
  --------------- --------- ------------------------------------------
  searchPhrase    String    The search phrase for phone numbers.
  lastContactId   String    Last searched contact ID for pagination.
  lastLeadId      String    Last searched lead ID for pagination.
  lastAccountId   String    Last searched account ID for pagination.
  searchLimit     Integer   

#### Return Type

**SearchNumberWrapper**

Wrapper with search results and pagination details.

------------------------------------------------------------------------

### `handleSearchById(recordId)`

`AURAENABLED`

Searches for a Contact, Lead, or Account by a given record ID.
Determines the object type based on the ID prefix.

#### Signature

``` apex
public static PhoneDetailsWrapper handleSearchById(String recordId)
```

#### Parameters

  Name       Type     Description
  ---------- -------- -------------------------------------
  recordId   String   The ID of the record to search for.

#### Return Type

**PhoneDetailsWrapper**

A wrapper containing the phone details of the found record.

------------------------------------------------------------------------

### `agregateToWrapper(contacts, leads, accounts)`

Aggregates contacts, leads, and accounts into a unified list of
PhoneDetailsWrapper objects. This method allows for a consolidated view
of entities based on phone search results.

#### Signature

``` apex
public static List<PhoneDetailsWrapper> agregateToWrapper(List<Contact> contacts, List<Lead> leads, List<Account> accounts)
```

#### Parameters

  Name       Type              Description
  ---------- ----------------- --------------------------
  contacts   List\<Contact\>   List of Contact records.
  leads      List\<Lead\>      List of Lead records.
  accounts   List\<Account\>   List of Account records.

#### Return Type

**List\<PhoneDetailsWrapper\>**

A list of PhoneDetailsWrapper objects combining provided contacts,
leads, and accounts.

------------------------------------------------------------------------

### `createTask(subject, activityDate, relatedObjectId, note, quakkerType)`

`AURAENABLED`

Creates a new Task record with specified parameters. Validates task
creation permissions before proceeding.

#### Signature

``` apex
public static String createTask(String subject, Datetime activityDate, String relatedObjectId, String note, String quakkerType)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  subject           String            The subject or title of the task.

  activityDate      Datetime          The date of the task activity.

  relatedObjectId   String            The ID of the related record (WhoId
                                      for leads/contacts).

  note              String            Additional details or notes for the
                                      task.

  quakkerType       String            The type of the task (e.g., To-Do
                                      Task).
  ------------------------------------------------------------------------

#### Return Type

**String**

The ID of the newly created task record.

------------------------------------------------------------------------

### `updateTask(id, status)`

`AURAENABLED`

Updates the status of an existing Task record identified by the given
ID. Checks for update permissions on Task object before proceeding.

#### Signature

``` apex
public static Boolean updateTask(String id, String status)
```

#### Parameters

  Name     Type     Description
  -------- -------- -------------------------------------
  id       String   The ID of the Task to be updated.
  status   String   The new status to set for the Task.

#### Return Type

**Boolean**

Boolean indicating success or failure of the update operation.

------------------------------------------------------------------------

### `getAssignedTasks(userId, offset)`

`AURAENABLED`

Retrieves tasks assigned to the specified user, applying pagination
based on the offset. Ensures field access permission before querying.

#### Signature

``` apex
public static List<TaskWrapper> getAssignedTasks(String userId, Integer offset)
```

#### Parameters

  Name     Type      Description
  -------- --------- ---------------------------------------------------
  userId   String    The ID of the User whose tasks are being queried.
  offset   Integer   The number of records to skip for pagination.

#### Return Type

**List\<TaskWrapper\>**

A list of TaskWrapper objects representing the user\'s assigned tasks.

------------------------------------------------------------------------

### `getAssignedTasksFresh(userId, offset)`

`AURAENABLED`

Retrieves tasks assigned to the specified user, applying pagination
based on the offset. Ensures field access permission before querying.

#### Signature

``` apex
public static List<TaskWrapper> getAssignedTasksFresh(String userId, Integer offset)
```

#### Parameters

  Name     Type      Description
  -------- --------- ---------------------------------------------------
  userId   String    The ID of the User whose tasks are being queried.
  offset   Integer   The number of records to skip for pagination.

#### Return Type

**List\<TaskWrapper\>**

A list of TaskWrapper objects representing the user\'s assigned tasks.

------------------------------------------------------------------------

### `getCallHistory(userId, offset)`

`AURAENABLED`

Retrieves tasks assigned to the specified user, applying pagination
based on the offset. Ensures field access permission before querying.

#### Signature

``` apex
public static List<CallHistoryWrapper> getCallHistory(Id userId, Integer offset)
```

#### Parameters

  Name     Type      Description
  -------- --------- ---------------------------------------------------
  userId   Id        The ID of the User whose tasks are being queried.
  offset   Integer   The number of records to skip for pagination.

#### Return Type

**List\<CallHistoryWrapper\>**

A list of TaskWrapper objects representing the user\'s assigned tasks.

------------------------------------------------------------------------

### `formatDateTime(dateTimeValue)`

Formats a DateTime object into a string using a specific date-time
format. Returns an empty string if the input DateTime is null.

#### Signature

``` apex
public static String formatDateTime(DateTime dateTimeValue)
```

#### Parameters

  Name            Type       Description
  --------------- ---------- --------------------------------
  dateTimeValue   DateTime   The DateTime object to format.

#### Return Type

**String**

A formatted date-time string or an empty string if input is null.

------------------------------------------------------------------------

### `getCampaignMembers(campaignId)`

`AURAENABLED`

Retrieves campaign members associated with a specified campaign ID.
Checks for field-level access before querying.

#### Signature

``` apex
public static List<CampaignMember> getCampaignMembers(String campaignId)
```

#### Parameters

  Name         Type     Description
  ------------ -------- ----------------------------------------------
  campaignId   String   The ID of the Campaign to fetch members for.

#### Return Type

**List\<CampaignMember\>**

A list of CampaignMember records associated with the campaign.

------------------------------------------------------------------------

### `createCampaignMembers(campaignId, membersJSON)`

`AURAENABLED`

Creates new campaign members from provided JSON data.

#### Signature

``` apex
public static void createCampaignMembers(String campaignId, String membersJSON)
```

#### Parameters

  Name          Type     Description
  ------------- -------- -------------------------------------------
  campaignId    String   The ID of the campaign to add members to.
  membersJSON   String   JSON string containing member data.

#### Return Type

**void**

------------------------------------------------------------------------

### `prepareCampaignMembers(campaignId, membersJSON)`

Prepares campaign member records from JSON data without database
operations.

#### Signature

``` apex
public static List<CampaignMember> prepareCampaignMembers(String campaignId, String membersJSON)
```

#### Parameters

  Name          Type     Description
  ------------- -------- -----------------------------------------
  campaignId    String   The ID of the campaign for the members.
  membersJSON   String   JSON string containing member data.

#### Return Type

**List\<CampaignMember\>**

List of CampaignMember records ready for database operations.

------------------------------------------------------------------------

### `updateCampaignMembers(campaignId, membersToAddJSON, membersToRemoveJSON)`

`AURAENABLED`

Updates campaign membership by adding new members and removing specified
members.

#### Signature

``` apex
public static List<CampaignMember> updateCampaignMembers(String campaignId, String membersToAddJSON, String membersToRemoveJSON)
```

#### Parameters

  Name                  Type     Description
  --------------------- -------- -----------------------------------
  campaignId            String   The ID of the campaign to update.
  membersToAddJSON      String   JSON string of members to add.
  membersToRemoveJSON   String   JSON string of members to remove.

#### Return Type

**List\<CampaignMember\>**

List of CampaignMember records that were successfully added.

------------------------------------------------------------------------

### `getQuickCampaignByCampaignId(campaignId)`

`AURAENABLED`

Fetches Quick Campaign records related to a specific Campaign ID.
Ensures read access to the QuickCampaign\_\_c object and its fields.

#### Signature

``` apex
public static List<QuickCampaign__c> getQuickCampaignByCampaignId(String campaignId)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  campaignId        String            The ID of the Campaign linked to
                                      Quick Campaigns.

  ------------------------------------------------------------------------

#### Return Type

\*\*List\<QuickCampaign\_\_c\>\*\*

A list of QuickCampaign\_\_c records associated with the given Campaign
ID.

------------------------------------------------------------------------

### `getQuickCampaignById(quickCampaignId)`

`AURAENABLED`

Retrieves a specific Quick Campaign record by its ID. Validates access
permissions before querying the record.

#### Signature

``` apex
public static List<QuickCampaign__c> getQuickCampaignById(String quickCampaignId)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  quickCampaignId   String            The ID of the QuickCampaign\_\_c
                                      record to retrieve.

  ------------------------------------------------------------------------

#### Return Type

\*\*List\<QuickCampaign\_\_c\>\*\*

A list containing the requested QuickCampaign\_\_c record, if
accessible.

------------------------------------------------------------------------

### `updateCampaignRecord(campaignId, callingPersonId, status, campaignStatus)`

`AURAENABLED`

Updates a campaign record with a new status and logs the change. Locks
the related QuickCampaign\_\_c record for update and modifies its JSON
structure.

#### Signature

``` apex
public static String updateCampaignRecord(String campaignId, String callingPersonId, String status, String campaignStatus)
```

#### Parameters

  Name              Type     Description
  ----------------- -------- -------------------------------------------------
  campaignId        String   The ID of the campaign to update.
  callingPersonId   String   The ID of the person making the call.
  status            String   The new status to apply to the campaign record.
  campaignStatus    String   

#### Return Type

**String**

------------------------------------------------------------------------

### `logCall(subject, startTime, callDuration, whoId, whatId, whatIdObjectApiName, campaignObjectName, campaignId, callResult, phone, note, type, quakkerType, externalCallId, listOfRecordsToCopyTask)`

`AURAENABLED`

Logs a call as a Task in Salesforce with detailed call information. This
method prepares and inserts a Task record based on the call details
provided. Ensures that the current user has create access on the Task
object.

#### Signature

``` apex
public static void logCall(String subject, Datetime startTime, Integer callDuration, String whoId, String whatId, String whatIdObjectApiName, String campaignObjectName, String campaignId, String callResult, String phone, String note, String type, String quakkerType, String externalCallId, List<RecordWrapper> listOfRecordsToCopyTask)
```

#### Parameters

  --------------------------------------------------------------------------------------
  Name                      Type                    Description
  ------------------------- ----------------------- ------------------------------------
  subject                   String                  The subject or title of the call
                                                    task.

  startTime                 Datetime                The start time of the call.

  callDuration              Integer                 The duration of the call in seconds.

  whoId                     String                  The ID of the Salesforce record that
                                                    represents the call\'s contact or
                                                    lead.

  whatId                    String                  The ID of the related Salesforce
                                                    record (e.g., Opportunity, Account)
                                                    associated with the call.

  whatIdObjectApiName       String                  API name of the related Salesforce
                                                    object for the whatId parameter.

  campaignObjectName        String                  

  campaignId                String                  

  callResult                String                  The result or outcome of the call
                                                    (e.g., Left Voicemail, Completed).

  phone                     String                  The phone number that was called.

  note                      String                  Additional notes or details about
                                                    the call.

  type                      String                  The type of call (e.g., Inbound,
                                                    Outbound).

  quakkerType               String                  The type of call as defined in the
                                                    Quakker system.

  externalCallId            String                  An external identifier for the call,
                                                    if available.

  listOfRecordsToCopyTask   List\<RecordWrapper\>   List of records to create duplicate
                                                    tasks for.
  --------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `logCallsCopy(taskAfterInsert, listOfRecords)`

Creates duplicate task records for related records.

#### Signature

``` apex
public static void logCallsCopy(Task taskAfterInsert, List<RecordWrapper> listOfRecords)
```

#### Parameters

  ------------------------------------------------------------------------------
  Name              Type                    Description
  ----------------- ----------------------- ------------------------------------
  taskAfterInsert   Task                    The original task record to
                                            duplicate.

  listOfRecords     List\<RecordWrapper\>   List of related records to create
                                            tasks for.
  ------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `prepareCallTask(subject, startTime, callDuration, whoId, ownerId, whatId, whatIdObjectApiName, campaignObjectName, campaignId, callResult, phone, note, type, quakkerType, externalCallId, isMainCall)`

Prepares a Task record with call information to be logged in Salesforce.
This method does not insert the Task record into the database but
returns a fully populated Task instance. Intended for use by methods
that log call activities where Task records are needed.

#### Signature

``` apex
public static Task prepareCallTask(String subject, Datetime startTime, Integer callDuration, String whoId, String ownerId, String whatId, String whatIdObjectApiName, String campaignObjectName, String campaignId, String callResult, String phone, String note, String type, String quakkerType, String externalCallId, Boolean isMainCall)
```

#### Parameters

  ----------------------------------------------------------------------------
  Name                  Type              Description
  --------------------- ----------------- ------------------------------------
  subject               String            The subject or title of the call
                                          task.

  startTime             Datetime          The start time of the call.

  callDuration          Integer           The duration of the call in seconds.

  whoId                 String            The ID of the Salesforce record that
                                          represents the call\'s contact or
                                          lead.

  ownerId               String            The ID of the user who owns the Task
                                          record. Defaults to the current user
                                          if null.

  whatId                String            The ID of the related Salesforce
                                          record (e.g., Opportunity, Account)
                                          associated with the call.

  whatIdObjectApiName   String            API name of the related Salesforce
                                          object for the whatId parameter.
                                          Used to dynamically set the relation
                                          if different from \"WhatId\".

  campaignObjectName    String            The API name of the Campaign object
                                          associated with the call.

  campaignId            String            The ID of the Campaign associated
                                          with the call.

  callResult            String            The result or outcome of the call
                                          (e.g., Left Voicemail, Completed).

  phone                 String            The phone number that was called.

  note                  String            Additional notes or details about
                                          the call.

  type                  String            The type of call (e.g., Inbound,
                                          Outbound).

  quakkerType           String            The subtype of the task, indicating
                                          the type of call (e.g., Inbound,
                                          Outbound).

  externalCallId        String            An external identifier for the call,
                                          if available.

  isMainCall            Boolean           A boolean flag indicating if the
                                          call is the main call or a copied
                                          call.
  ----------------------------------------------------------------------------

#### Return Type

**Task**

A Task object populated with the provided call information.

## Classes

### UserWrapper Class

Wrapper class for User records to be serialized and returned to the
client.

#### Fields

##### `user`

`AURAENABLED`

###### Signature

``` apex
public user
```

###### Type

User

------------------------------------------------------------------------

##### `orgId`

`AURAENABLED`

###### Signature

``` apex
public orgId
```

###### Type

String

------------------------------------------------------------------------

##### `orgName`

`AURAENABLED`

###### Signature

``` apex
public orgName
```

###### Type

String

------------------------------------------------------------------------

##### `sipLogin`

`AURAENABLED`

###### Signature

``` apex
public sipLogin
```

###### Type

String

------------------------------------------------------------------------

##### `sipPassword`

`AURAENABLED`

###### Signature

``` apex
public sipPassword
```

###### Type

String

------------------------------------------------------------------------

##### `namespace`

`AURAENABLED`

###### Signature

``` apex
public namespace
```

###### Type

String

### TaskWrapper Class

Wrapper class for Task records to be serialized and returned to the
client.

#### Fields

##### `task`

`AURAENABLED`

###### Signature

``` apex
public task
```

###### Type

Task

------------------------------------------------------------------------

##### `whoType`

`AURAENABLED`

###### Signature

``` apex
public whoType
```

###### Type

String

------------------------------------------------------------------------

##### `icon`

`AURAENABLED`

###### Signature

``` apex
public icon
```

###### Type

String

------------------------------------------------------------------------

##### `account`

`AURAENABLED`

###### Signature

``` apex
public account
```

###### Type

Account

------------------------------------------------------------------------

##### `hasAccount`

`AURAENABLED`

###### Signature

``` apex
public hasAccount
```

###### Type

Boolean

### CallHistoryWrapper Class

Wrapper class for Call History records to be serialized and returned to
the client.

#### Fields

##### `id`

`AURAENABLED`

###### Signature

``` apex
public id
```

###### Type

Id

------------------------------------------------------------------------

##### `subject`

`AURAENABLED`

###### Signature

``` apex
public subject
```

###### Type

String

------------------------------------------------------------------------

##### `type`

`AURAENABLED`

###### Signature

``` apex
public type
```

###### Type

String

------------------------------------------------------------------------

##### `quakkerType`

`AURAENABLED`

###### Signature

``` apex
public quakkerType
```

###### Type

String

------------------------------------------------------------------------

##### `startDateTime`

`AURAENABLED`

###### Signature

``` apex
public startDateTime
```

###### Type

String

------------------------------------------------------------------------

##### `whoId`

`AURAENABLED`

###### Signature

``` apex
public whoId
```

###### Type

Id

------------------------------------------------------------------------

##### `whoType`

`AURAENABLED`

###### Signature

``` apex
public whoType
```

###### Type

String

------------------------------------------------------------------------

##### `account`

`AURAENABLED`

###### Signature

``` apex
public account
```

###### Type

Account

------------------------------------------------------------------------

##### `hasAccount`

`AURAENABLED`

###### Signature

``` apex
public hasAccount
```

###### Type

Boolean

------------------------------------------------------------------------

##### `whatId`

`AURAENABLED`

###### Signature

``` apex
public whatId
```

###### Type

Id

------------------------------------------------------------------------

##### `name`

`AURAENABLED`

###### Signature

``` apex
public name
```

###### Type

String

------------------------------------------------------------------------

##### `phone`

`AURAENABLED`

###### Signature

``` apex
public phone
```

###### Type

String

------------------------------------------------------------------------

##### `icon`

`AURAENABLED`

###### Signature

``` apex
public icon
```

###### Type

String

------------------------------------------------------------------------

##### `stringified`

`AURAENABLED`

###### Signature

``` apex
public stringified
```

###### Type

String

### SearchNumberWrapper Class

Wrapper class for search results and pagination details to be serialized
and returned to the client.

#### Fields

##### `wrappersList`

`AURAENABLED`

###### Signature

``` apex
public wrappersList
```

###### Type

List\<PhoneDetailsWrapper\>

------------------------------------------------------------------------

##### `lastContactId`

`AURAENABLED`

###### Signature

``` apex
public lastContactId
```

###### Type

String

------------------------------------------------------------------------

##### `lastLeadId`

`AURAENABLED`

###### Signature

``` apex
public lastLeadId
```

###### Type

String

------------------------------------------------------------------------

##### `lastAccountId`

`AURAENABLED`

###### Signature

``` apex
public lastAccountId
```

###### Type

String

### PhoneDetailsWrapper Class

Wrapper class for Contact, Lead, and Account records to be serialized
and returned to the client.

#### Fields

##### `Id`

`AURAENABLED`

###### Signature

``` apex
public Id
```

###### Type

Id

------------------------------------------------------------------------

##### `objectApiName`

`AURAENABLED`

###### Signature

``` apex
public objectApiName
```

###### Type

String

------------------------------------------------------------------------

##### `Phone`

`AURAENABLED`

###### Signature

``` apex
public Phone
```

###### Type

String

------------------------------------------------------------------------

##### `MobilePhone`

`AURAENABLED`

###### Signature

``` apex
public MobilePhone
```

###### Type

String

------------------------------------------------------------------------

##### `Name`

`AURAENABLED`

###### Signature

``` apex
public Name
```

###### Type

String

------------------------------------------------------------------------

##### `Title`

`AURAENABLED`

###### Signature

``` apex
public Title
```

###### Type

String

------------------------------------------------------------------------

##### `Account`

`AURAENABLED`

###### Signature

``` apex
public Account
```

###### Type

Account

------------------------------------------------------------------------

##### `hasAccount`

`AURAENABLED`

###### Signature

``` apex
public hasAccount
```

###### Type

Boolean

------------------------------------------------------------------------

##### `stringified`

`AURAENABLED`

###### Signature

``` apex
public stringified
```

###### Type

String

------------------------------------------------------------------------

##### `icon`

`AURAENABLED`

###### Signature

``` apex
public icon
```

###### Type

String

#### Constructors

##### `PhoneDetailsWrapper(contactForDetails)`

###### Signature

``` apex
public PhoneDetailsWrapper(Contact contactForDetails)
```

###### Parameters

  Name                Type      Description
  ------------------- --------- -------------
  contactForDetails   Contact   

------------------------------------------------------------------------

##### `PhoneDetailsWrapper(leadForDetails)`

###### Signature

``` apex
public PhoneDetailsWrapper(Lead leadForDetails)
```

###### Parameters

  Name             Type   Description
  ---------------- ------ -------------
  leadForDetails   Lead   

------------------------------------------------------------------------

##### `PhoneDetailsWrapper(accountForDetails)`

###### Signature

``` apex
public PhoneDetailsWrapper(Account accountForDetails)
```

###### Parameters

  Name                Type      Description
  ------------------- --------- -------------
  accountForDetails   Account   

# QuakkerContainerController Class

QuakkerContainer Aura Component controller class.

**Group** Quakker

**Author** katnyb

**Date** 25-11-2025

## Namespace

quakker

## Methods

### `getSetup()`

`AURAENABLED`

Fetches setup data for the app.

#### Signature

``` apex
public static SetupWrapper getSetup()
```

#### Return Type

**SetupWrapper**

Wrapper containing setup data.

------------------------------------------------------------------------

### `getPresenceStatuses()`

`AURAENABLED`

Fetches the presence statuses available to the current user.

#### Signature

``` apex
public static List<SObject> getPresenceStatuses()
```

#### Return Type

**List\<SObject\>**

List of presence statuses.

## Classes

### SetupWrapper Class

Wrapper class for app setup details to be serialized and returned to the
client.

#### Fields

##### `namespace`

`AURAENABLED`

###### Signature

``` apex
public namespace
```

###### Type

String

------------------------------------------------------------------------

##### `featureOmni`

`AURAENABLED`

###### Signature

``` apex
public featureOmni
```

###### Type

Boolean

------------------------------------------------------------------------

##### `featureSMSOneWay`

`AURAENABLED`

###### Signature

``` apex
public featureSMSOneWay
```

###### Type

Boolean

------------------------------------------------------------------------

##### `featureSMSTwoWay`

`AURAENABLED`

###### Signature

``` apex
public featureSMSTwoWay
```

###### Type

Boolean

# QuakkerContainerTestUtils Class

Utility class for testing QuakkerContainer

**Group** Quakker

**Author** katnyb

**Date** 03-03-2025

## Namespace

quakker

## Fields

### `forceQuakkerNamespace`

#### Signature

``` apex
public static forceQuakkerNamespace
```

#### Type

Boolean

------------------------------------------------------------------------

### `forceException`

#### Signature

``` apex
public static forceException
```

#### Type

Boolean

------------------------------------------------------------------------

### `forceObjectsNotExist`

#### Signature

``` apex
public static forceObjectsNotExist
```

#### Type

Boolean

------------------------------------------------------------------------

### `mockPresenceStatusesExist`

#### Signature

``` apex
public static mockPresenceStatusesExist
```

#### Type

Boolean

------------------------------------------------------------------------

### `featureOmniChannelSyncValue`

#### Signature

``` apex
public static featureOmniChannelSyncValue
```

#### Type

Boolean

------------------------------------------------------------------------

### `featureSMSOneWayValue`

#### Signature

``` apex
public static featureSMSOneWayValue
```

#### Type

Boolean

------------------------------------------------------------------------

### `featureSMSTwoWayValue`

#### Signature

``` apex
public static featureSMSTwoWayValue
```

#### Type

Boolean

## Methods

### `getNamespaceForTest()`

Gets namespace for testing

#### Signature

``` apex
public static String getNamespaceForTest()
```

#### Return Type

**String**

String representing namespace

------------------------------------------------------------------------

### `checkObjectsExistForTest()`

Checks if objects exist for testing

#### Signature

``` apex
public static Boolean checkObjectsExistForTest()
```

#### Return Type

**Boolean**

Boolean indicating if objects exist

------------------------------------------------------------------------

### `getFeatureFlagForTest(featureName)`

Gets feature flag value for testing

#### Signature

``` apex
public static Boolean getFeatureFlagForTest(String featureName)
```

#### Parameters

  Name          Type     Description
  ------------- -------- --------------------------
  featureName   String   Name of the feature flag

#### Return Type

**Boolean**

Boolean value of the feature flag

## Classes

### TestException Class

Custom exception for testing

# QuakkerTestDataFactory Class

`ISTEST`

Controller class for the whole PhoneApp component and childs

**Group** Quakker

**Author** katnyb

**Date** 29-08-2024

## Namespace

quakker

## Methods

### `createSampleAccount()`

Creates a sample Account with default values

#### Signature

``` apex
public static Account createSampleAccount()
```

#### Return Type

**Account**

Account A test account with the name \'Test Account\'

------------------------------------------------------------------------

### `createCustomAccount(accName)`

Creates a custom Account with specified name

#### Signature

``` apex
public static Account createCustomAccount(String accName)
```

#### Parameters

  Name      Type     Description
  --------- -------- -----------------------------------
  accName   String   The name to assign to the Account

#### Return Type

**Account**

Account The created Account record

------------------------------------------------------------------------

### `createSampleUser()`

Creates a sample User with default values

#### Signature

``` apex
public static User createSampleUser()
```

#### Return Type

**User**

User A test User with the Standard User profile

------------------------------------------------------------------------

### `createCustomUser(username, lastName, email, alias, timeZoneSidKey, localeSidKey, languageLocaleKey, profileId)`

Creates a custom User with specified values

#### Signature

``` apex
public static User createCustomUser(String username, String lastName, String email, String alias, String timeZoneSidKey, String localeSidKey, String languageLocaleKey, String profileId)
```

#### Parameters

  Name                Type     Description
  ------------------- -------- ----------------------------------
  username            String   The username for the User
  lastName            String   The last name for the User
  email               String   The email for the User
  alias               String   The alias for the User
  timeZoneSidKey      String   The time zone for the User
  localeSidKey        String   The locale for the User
  languageLocaleKey   String   The language locale for the User
  profileId           String   The profile ID for the User

#### Return Type

**User**

User The created User record

------------------------------------------------------------------------

### `createSampleUserAppSettings(userId)`

Creates sample Quakker app settings for a specific user

#### Signature

``` apex
public static QuakkerAppSettings__c createSampleUserAppSettings(Id userId)
```

#### Parameters

  Name     Type   Description
  -------- ------ ---------------------------------------------------
  userId   Id     The ID of the User to associate with the settings

#### Return Type

\*\*QuakkerAppSettings\_\_c\*\*

QuakkerAppSettings\_\_c The created settings record

------------------------------------------------------------------------

### `createSampleGlobalAppSettings()`

Creates sample global Quakker app settings

#### Signature

``` apex
public static QuakkerAppSettings__c createSampleGlobalAppSettings()
```

#### Return Type

\*\*QuakkerAppSettings\_\_c\*\*

QuakkerAppSettings\_\_c The created global settings record

------------------------------------------------------------------------

### `createCustomSettings(userId, selectedObjects, callResults, isGlobal)`

Creates custom Quakker app settings with specified values

#### Signature

``` apex
public static QuakkerAppSettings__c createCustomSettings(Id userId, String selectedObjects, String callResults, Boolean isGlobal)
```

#### Parameters

  Name              Type      Description
  ----------------- --------- ---------------------------------------------------
  userId            Id        The ID of the User to associate with the settings
  selectedObjects   String    The selected objects string
  callResults       String    The call results string
  isGlobal          Boolean   Boolean indicating if the settings are global

#### Return Type

\*\*QuakkerAppSettings\_\_c\*\*

QuakkerAppSettings\_\_c The created settings record

------------------------------------------------------------------------

### `createTestCall(ownerId)`

Creates a test Call (Task) record

#### Signature

``` apex
public static Task createTestCall(Id ownerId)
```

#### Parameters

  Name      Type   Description
  --------- ------ -----------------------------------------------
  ownerId   Id     The ID of the User to associate with the Call

#### Return Type

**Task**

Task The created Call record

------------------------------------------------------------------------

### `createPermissionSetAssignment(assigneeId, permissionSetId)`

Creates a Permission Set Assignment

#### Signature

``` apex
public static PermissionSetAssignment createPermissionSetAssignment(Id assigneeId, Id permissionSetId)
```

#### Parameters

  Name              Type   Description
  ----------------- ------ ----------------------------------------------------
  assigneeId        Id     The ID of the User to assign the permission set to
  permissionSetId   Id     The ID of the Permission Set to assign

#### Return Type

**PermissionSetAssignment**

PermissionSetAssignment The created Permission Set Assignment record

------------------------------------------------------------------------

### `createSampleCampaign()`

Creates a sample Campaign with default values

#### Signature

``` apex
public static Campaign createSampleCampaign()
```

#### Return Type

**Campaign**

Campaign A test Campaign with the name \'Test Campaign\'

------------------------------------------------------------------------

### `createCustomCampaign(campaignName)`

Creates a custom Campaign with a specified name

#### Signature

``` apex
public static Campaign createCustomCampaign(String campaignName)
```

#### Parameters

  Name           Type     Description
  -------------- -------- ------------------------------------
  campaignName   String   The name to assign to the Campaign

#### Return Type

**Campaign**

Campaign The created Campaign record

------------------------------------------------------------------------

### `createSampleQuickCampaign()`

Creates a sample Quick Campaign with default values

#### Signature

``` apex
public static QuickCampaign__c createSampleQuickCampaign()
```

#### Return Type

\*\*QuickCampaign\_\_c\*\*

QuickCampaign\_\_c The created Quick Campaign record

------------------------------------------------------------------------

### `createCustomQuickCampaign(campaignName, campaignJSON, campaignId)`

Creates a custom Quick Campaign with specified values

#### Signature

``` apex
public static QuickCampaign__c createCustomQuickCampaign(String campaignName, String campaignJSON, Id campaignId)
```

#### Parameters

  Name           Type     Description
  -------------- -------- ------------------------------------------
  campaignName   String   The name to assign to the Quick Campaign
  campaignJSON   String   The JSON string containing campaign data
  campaignId     Id       The ID of the related Campaign

#### Return Type

\*\*QuickCampaign\_\_c\*\*

QuickCampaign\_\_c The created Quick Campaign record

------------------------------------------------------------------------

### `createCompleteAppSettings(userId, isGlobal)`

Creates a complete QuakkerAppSettings\_\_c record with all fields
populated

#### Signature

``` apex
public static QuakkerAppSettings__c createCompleteAppSettings(Id userId, Boolean isGlobal)
```

#### Parameters

  Name       Type      Description
  ---------- --------- ------------------------------------------------
  userId     Id        The ID of the user who will own the settings
  isGlobal   Boolean   Boolean indicating if this is a global setting

#### Return Type

\*\*QuakkerAppSettings\_\_c\*\*

QuakkerAppSettings\_\_c The created settings record

# RecordWrapper Class

Wrapper class for single record.

**Group** Quakker

**Author** katnyb

**Date** 13-11-2024

## Namespace

quakker

## Properties

### `id`

`AURAENABLED`

#### Signature

``` apex
public id
```

#### Type

String

------------------------------------------------------------------------

### `name`

`AURAENABLED`

#### Signature

``` apex
public name
```

#### Type

String

------------------------------------------------------------------------

### `objectApiName`

`AURAENABLED`

#### Signature

``` apex
public objectApiName
```

#### Type

String

# SettingsController Class

Controller class for the Quakker app settings component. Handles the
retrieval and saving of app settings.

**Group** Quakker

**Author** katnyb

**Date** 27-03-2024

## Namespace

quakker

## Methods

### `isUserAdmin()`

`AURAENABLED`

Checks if the current user is an admin based on a specific permission
set assignment.

#### Signature

``` apex
public static Boolean isUserAdmin()
```

#### Return Type

**Boolean**

Boolean indicating if the current user has the admin permission set.

------------------------------------------------------------------------

### `getQuakkerAppSettings()`

`AURAENABLED`

Retrieves the current user\'s Quakker app settings. If no specific
settings are found for the user, global settings are returned. Defaults
are provided if no settings exist.

#### Signature

``` apex
public static SettingsWrapper getQuakkerAppSettings()
```

#### Return Type

**SettingsWrapper**

SettingsWrapper containing the selected objects and call results
settings.

------------------------------------------------------------------------

### `saveQuakkerAppSettings(objectNames, appScale, showSIPLogs, allowMultipleTasks, clickToDialInstant)`

`AURAENABLED`

Saves the Quakker app settings for the current user. If no settings
exist, a new record is created. Updates the existing settings record if
it exists.

#### Signature

``` apex
public static void saveQuakkerAppSettings(String objectNames, String appScale, Boolean showSIPLogs, Boolean allowMultipleTasks, Boolean clickToDialInstant)
```

#### Parameters

  ---------------------------------------------------------------------------
  Name                 Type              Description
  -------------------- ----------------- ------------------------------------
  objectNames          String            Comma-separated string of object
                                         names to be selected in the app
                                         settings.

  appScale             String            

  showSIPLogs          Boolean           

  allowMultipleTasks   Boolean           

  clickToDialInstant   Boolean           
  ---------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `saveGlobalQuakkerAppSettings(webSocketAddress, objectNames, callResults, appScale, textMessageProvider, clickToDialInstant)`

`AURAENABLED`

Saves the Quakker app settings for the org. If no settings exist, a new
record is created. Updates the existing settings record if it exists.

#### Signature

``` apex
public static void saveGlobalQuakkerAppSettings(String webSocketAddress, String objectNames, String callResults, String appScale, String textMessageProvider, Boolean clickToDialInstant)
```

#### Parameters

  ----------------------------------------------------------------------------
  Name                  Type              Description
  --------------------- ----------------- ------------------------------------
  webSocketAddress      String            

  objectNames           String            Comma-separated string of object
                                          names to be selected in the app
                                          settings.

  callResults           String            Comma-separated string of call
                                          results to be used in the app
                                          settings.

  appScale              String            

  textMessageProvider   String            

  clickToDialInstant    Boolean           
  ----------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `getObjectsToSelect()`

`AURAENABLED`

Retrieves a list of objects that can be selected in the Quakker app
settings. This list includes custom objects that are related to the Task
object through reference fields.

#### Signature

``` apex
public static List<ObjectsToSelectWrapper> getObjectsToSelect()
```

#### Return Type

**List\<ObjectsToSelectWrapper\>**

List of ObjectsToSelectWrapper each representing an object that can be
selected.

------------------------------------------------------------------------

### `getTextMessagesProviders()`

`AURAENABLED`

Retrieves text messages settings for the org.

#### Signature

``` apex
public static TextMessagesSettingsWrapper getTextMessagesProviders()
```

#### Return Type

**TextMessagesSettingsWrapper**

TextMessagesSettingsWrapper containing the endpoint URL, API username,
API password, and decryption key.

------------------------------------------------------------------------

### `updateTextMessagesSettings(settings)`

`AURAENABLED`

Updates the text messages settings for the org.

#### Signature

``` apex
public static String updateTextMessagesSettings(Map<String,String> settings)
```

#### Parameters

  -----------------------------------------------------------------------------
  Name              Type                   Description
  ----------------- ---------------------- ------------------------------------
  settings          Map\<String,String\>   Map containing the webservice
                                           endpoint, API username, API
                                           password, and decryption key.

  -----------------------------------------------------------------------------

#### Return Type

**String**

String indicating the status of the update.

------------------------------------------------------------------------

### `createMetadataValue(field, value)`

Creates a custom metadata value object.

#### Signature

``` apex
private static Metadata.CustomMetadataValue createMetadataValue(String field, String value)
```

#### Parameters

  Name    Type     Description
  ------- -------- ------------------
  field   String   The field name.
  value   String   The field value.

#### Return Type

**Metadata.CustomMetadataValue**

Metadata.CustomMetadataValue object.

------------------------------------------------------------------------

### `checkObjectAccessibility(objectName)`

Checks if an object is accessible to the current user.

#### Signature

``` apex
private static Boolean checkObjectAccessibility(String objectName)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  objectName        String            The name of the object to check
                                      accessibility for.

  ------------------------------------------------------------------------

#### Return Type

**Boolean**

Boolean indicating if the object is accessible.

## Classes

### SettingsWrapper Class

Wrapper class to hold the Quakker app settings.

#### Properties

##### `textMessageProvider`

`AURAENABLED`

###### Signature

``` apex
public textMessageProvider
```

###### Type

String

------------------------------------------------------------------------

##### `webSocketAddress`

`AURAENABLED`

###### Signature

``` apex
public webSocketAddress
```

###### Type

String

------------------------------------------------------------------------

##### `selectedObjects`

`AURAENABLED`

###### Signature

``` apex
public selectedObjects
```

###### Type

String

------------------------------------------------------------------------

##### `callResults`

`AURAENABLED`

###### Signature

``` apex
public callResults
```

###### Type

String

------------------------------------------------------------------------

##### `scale`

`AURAENABLED`

###### Signature

``` apex
public scale
```

###### Type

String

------------------------------------------------------------------------

##### `showSIPLogs`

`AURAENABLED`

###### Signature

``` apex
public showSIPLogs
```

###### Type

Boolean

------------------------------------------------------------------------

##### `allowMultipleTasks`

`AURAENABLED`

###### Signature

``` apex
public allowMultipleTasks
```

###### Type

Boolean

------------------------------------------------------------------------

##### `clickToDialInstant`

`AURAENABLED`

###### Signature

``` apex
public clickToDialInstant
```

###### Type

Boolean

------------------------------------------------------------------------

##### `globalSettings`

`AURAENABLED`

###### Signature

``` apex
public globalSettings
```

###### Type

Boolean

### TextMessagesSettingsWrapper Class

Wrapper class for text messages settings.

#### Properties

##### `providerName`

`AURAENABLED`

###### Signature

``` apex
public providerName
```

###### Type

String

------------------------------------------------------------------------

##### `webserviceEndpoint`

`AURAENABLED`

###### Signature

``` apex
public webserviceEndpoint
```

###### Type

String

------------------------------------------------------------------------

##### `apiUsername`

`AURAENABLED`

###### Signature

``` apex
public apiUsername
```

###### Type

String

------------------------------------------------------------------------

##### `apiPassword`

`AURAENABLED`

###### Signature

``` apex
public apiPassword
```

###### Type

String

------------------------------------------------------------------------

##### `userToken`

`AURAENABLED`

###### Signature

``` apex
public userToken
```

###### Type

String

------------------------------------------------------------------------

##### `decryptionKey`

`AURAENABLED`

###### Signature

``` apex
public decryptionKey
```

###### Type

String

### ObjectsToSelectWrapper Class

Wrapper class for objects

#### Properties

##### `value`

`AURAENABLED`

###### Signature

``` apex
public value
```

###### Type

String

------------------------------------------------------------------------

##### `label`

`AURAENABLED`

###### Signature

``` apex
public label
```

###### Type

String

# SingleTextMessageWrapper Class

Wrapper class for single text messages.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Properties

### `recordId`

`AURAENABLED`

#### Signature

``` apex
public recordId
```

#### Type

String

------------------------------------------------------------------------

### `sender`

`AURAENABLED`

#### Signature

``` apex
public sender
```

#### Type

String

------------------------------------------------------------------------

### `receiver`

`AURAENABLED`

#### Signature

``` apex
public receiver
```

#### Type

String

------------------------------------------------------------------------

### `message`

`AURAENABLED`

#### Signature

``` apex
public message
```

#### Type

String

------------------------------------------------------------------------

### `smsId`

#### Signature

``` apex
public smsId
```

#### Type

String

------------------------------------------------------------------------

### `errorMessage`

#### Signature

``` apex
public errorMessage
```

#### Type

String

------------------------------------------------------------------------

### `sessionId`

#### Signature

``` apex
public sessionId
```

#### Type

String

------------------------------------------------------------------------

### `cookie`

#### Signature

``` apex
public cookie
```

#### Type

String

# TextMessageBulkInvocable Class

Invocable method for sending bulk text messages.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Fields

### `isTestMode`

`TESTVISIBLE`

#### Signature

``` apex
private static isTestMode
```

#### Type

Boolean

## Methods

### `sendBulkTextMessage(requests)`

`INVOCABLEMETHOD`

Sends bulk text messages to multiple recipients.

#### Signature

``` apex
public static List<QuakkerTextMessageReport__c> sendBulkTextMessage(List<BulkTextMessageRequest> requests)
```

#### Parameters

  ---------------------------------------------------------------------------------------
  Name              Type                             Description
  ----------------- -------------------------------- ------------------------------------
  requests          List\<BulkTextMessageRequest\>   List of BulkTextMessageRequest
                                                     objects.

  ---------------------------------------------------------------------------------------

#### Return Type

\*\*List\<QuakkerTextMessageReport\_\_c\>\*\*

List of QuakkerTextMessageReport\_\_c objects.

## Classes

### BulkTextMessageRequest Class

Wrapper class for single text message.

#### Fields

##### `massagesWrapperList`

`OTHER`

###### Signature

``` apex
public massagesWrapperList
```

###### Type

List\<SingleTextMessageWrapper\>

------------------------------------------------------------------------

##### `source`

`OTHER`

###### Signature

``` apex
public source
```

###### Type

String

# TextMessageController Class

This class is used to handle text messages processing and history.

**Group** Quakker

**Author** katnyb

**Date** 23-07-2024

## Namespace

quakker

## Methods

### `getMessagesForCurrentUserCached(phoneNumber)`

`AURAENABLED`

Get messages for current user, cached version

#### Signature

``` apex
public static List<MessageWrapper> getMessagesForCurrentUserCached(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- ------------------------------------------------
  phoneNumber   String   \- Optional phone number to filter messages by

#### Return Type

**List\<MessageWrapper\>**

List\<MessageWrapper\> - List of messages the current user has access to

------------------------------------------------------------------------

### `getMessagesForCurrentUserFresh(phoneNumber)`

`AURAENABLED`

Get messages for current user, fresh version

#### Signature

``` apex
public static List<MessageWrapper> getMessagesForCurrentUserFresh(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- ------------------------------------------------
  phoneNumber   String   \- Optional phone number to filter messages by

#### Return Type

**List\<MessageWrapper\>**

List\<MessageWrapper\> - List of messages the current user has access to

------------------------------------------------------------------------

### `getMessagesForCurrentUser(phoneNumber)`

`SUPPRESSWARNINGS`

Get all messages for current user, filtered by record access permissions

#### Signature

``` apex
public static List<MessageWrapper> getMessagesForCurrentUser(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- ------------------------------------------------
  phoneNumber   String   \- Optional phone number to filter messages by

#### Return Type

**List\<MessageWrapper\>**

List\<MessageWrapper\> - List of messages the current user has access to

------------------------------------------------------------------------

### `getMessagesById(messageId)`

`AURAENABLED`

Get messages by ID

#### Signature

``` apex
public static List<MessageWrapper> getMessagesById(String messageId)
```

#### Parameters

  Name        Type     Description
  ----------- -------- -------------
  messageId   String   \- String

#### Return Type

**List\<MessageWrapper\>**

List\<MessageWrapper\> - List of messages with the specified ID

------------------------------------------------------------------------

### `updateMessageHistoryAndTask(message, agentPhone, personPhone, personObject, personId, personName, smsId)`

`AURAENABLED`

Update message history and task

#### Signature

``` apex
public static void updateMessageHistoryAndTask(String message, String agentPhone, String personPhone, String personObject, String personId, String personName, String smsId)
```

#### Parameters

  Name           Type     Description
  -------------- -------- -------------
  message        String   \- String
  agentPhone     String   \- String
  personPhone    String   \- String
  personObject   String   \- String
  personId       String   \- String
  personName     String   \- String
  smsId          String   \- String

#### Return Type

**void**

Boolean

------------------------------------------------------------------------

### `updateMessageHistoryAndTaskForCampaign(message, agentPhone, campaignId, campaignName, objectApiName, reportId)`

`AURAENABLED`

Update message history and task for campaign

#### Signature

``` apex
public static void updateMessageHistoryAndTaskForCampaign(String message, String agentPhone, String campaignId, String campaignName, String objectApiName, String reportId)
```

#### Parameters

  Name            Type     Description
  --------------- -------- -------------
  message         String   \- String
  agentPhone      String   \- String
  campaignId      String   \- String
  campaignName    String   \- String
  objectApiName   String   \- String
  reportId        String   \- String

#### Return Type

**void**

void

------------------------------------------------------------------------

### `updateTextHistoryController(textMessage, accessLevel)`

Update message history controller

#### Signature

``` apex
public static Boolean updateTextHistoryController(TextMessageWrapper textMessage, AccessLevel accessLevel)
```

#### Parameters

  Name          Type                 Description
  ------------- -------------------- -----------------------
  textMessage   TextMessageWrapper   \- TextMessageWrapper
  accessLevel   AccessLevel          

#### Return Type

**Boolean**

Boolean

------------------------------------------------------------------------

### `updateTextHistoryHelper(textMessage, accessLevel)`

Update message history helper

#### Signature

``` apex
public static void updateTextHistoryHelper(TextMessageWrapper textMessage, AccessLevel accessLevel)
```

#### Parameters

  Name          Type                 Description
  ------------- -------------------- -----------------------
  textMessage   TextMessageWrapper   \- TextMessageWrapper
  accessLevel   AccessLevel          

#### Return Type

**void**

Boolean

------------------------------------------------------------------------

### `syncHistoryWithNewObjects(personPhoneTextMessageNumbers, personPhoneRegex, agentPhoneNumber, accessLevel)`

#### Signature

``` apex
private static void syncHistoryWithNewObjects(List<PersonWrapper> personPhoneTextMessageNumbers, String personPhoneRegex, String agentPhoneNumber, AccessLevel accessLevel)
```

#### Parameters

  Name                            Type                    Description
  ------------------------------- ----------------------- -------------
  personPhoneTextMessageNumbers   List\<PersonWrapper\>   
  personPhoneRegex                String                  
  agentPhoneNumber                String                  
  accessLevel                     AccessLevel             

#### Return Type

**void**

------------------------------------------------------------------------

### `sendBulkTextMessageWrapper(massagesWrapperList, source)`

`AURAENABLED`

Send bulk text message wrapper

#### Signature

``` apex
public static List<QuakkerTextMessageReport__c> sendBulkTextMessageWrapper(List<SingleTextMessageWrapper> massagesWrapperList, String source)
```

#### Parameters

  ---------------------------------------------------------------------------------------------
  Name                  Type                               Description
  --------------------- ---------------------------------- ------------------------------------
  massagesWrapperList   List\<SingleTextMessageWrapper\>   \- List\<SingleTextMessageWrapper\>

  source                String                             \- String
  ---------------------------------------------------------------------------------------------

#### Return Type

\*\*List\<QuakkerTextMessageReport\_\_c\>\*\*

List\<QuakkerTextMessageReport\_\_c\>

------------------------------------------------------------------------

### `sendSingleTextMessageWrapper(message, sender, receiver, recordId, eventBased, payload)`

`AURAENABLED`

Send single text message wrapper with event-based processing option

#### Signature

``` apex
public static WrapperResult sendSingleTextMessageWrapper(String message, String sender, String receiver, String recordId, Boolean eventBased, String payload)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  message           String            \- String

  sender            String            \- String

  receiver          String            \- String

  recordId          String            \- String

  eventBased        Boolean           \- Boolean - Whether to use
                                      event-based processing

  payload           String            \- String - JSON payload for
                                      event-based processing
  ------------------------------------------------------------------------

#### Return Type

**WrapperResult**

WrapperResult

------------------------------------------------------------------------

### `clearPhoneNumber(phoneNumber)`

Clear phone number

#### Signature

``` apex
public static String clearPhoneNumber(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- -------------
  phoneNumber   String   \- String

#### Return Type

**String**

String

------------------------------------------------------------------------

### `getPhoneRegex(phoneNumber)`

Get phone regex

#### Signature

``` apex
private static String getPhoneRegex(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- -------------
  phoneNumber   String   \- String

#### Return Type

**String**

String

------------------------------------------------------------------------

### `comparePhoneNumbers(phone1, phone2)`

Compare phone numbers

#### Signature

``` apex
private static Boolean comparePhoneNumbers(String phone1, String phone2)
```

#### Parameters

  Name     Type     Description
  -------- -------- -------------
  phone1   String   \- String
  phone2   String   \- String

#### Return Type

**Boolean**

Boolean

------------------------------------------------------------------------

### `publishPlatformEvent(agentPhoneNumber, personPhoneNumber, personId, direction, error)`

Publish platform event

#### Signature

``` apex
private static void publishPlatformEvent(String agentPhoneNumber, String personPhoneNumber, String personId, String direction, String error)
```

#### Parameters

  Name                Type     Description
  ------------------- -------- -------------
  agentPhoneNumber    String   \- String
  personPhoneNumber   String   \- String
  personId            String   
  direction           String   
  error               String   

#### Return Type

**void**

void

## Classes

### PersonWrapper Class

Wrapper for person

#### Properties

##### `Id`

###### Signature

``` apex
public Id
```

###### Type

String

------------------------------------------------------------------------

##### `Name`

###### Signature

``` apex
public Name
```

###### Type

String

------------------------------------------------------------------------

##### `ObjectApiName`

###### Signature

``` apex
public ObjectApiName
```

###### Type

String

#### Constructors

##### `PersonWrapper(Id, Name, ObjectApiName)`

###### Signature

``` apex
public PersonWrapper(String Id, String Name, String ObjectApiName)
```

###### Parameters

  Name            Type     Description
  --------------- -------- -------------
  Id              String   
  Name            String   
  ObjectApiName   String   

### WrapperResult Class

Wrapper for result

#### Properties

##### `smsId`

`AURAENABLED`

###### Signature

``` apex
public smsId
```

###### Type

String

------------------------------------------------------------------------

##### `success`

`AURAENABLED`

###### Signature

``` apex
public success
```

###### Type

Boolean

------------------------------------------------------------------------

##### `errorMessage`

`AURAENABLED`

###### Signature

``` apex
public errorMessage
```

###### Type

String

### MessageWrapper Class

Wrapper for single text message record

#### Properties

##### `Id`

`AURAENABLED`

###### Signature

``` apex
public Id
```

###### Type

String

------------------------------------------------------------------------

##### `MessageId`

`AURAENABLED`

###### Signature

``` apex
public MessageId
```

###### Type

String

------------------------------------------------------------------------

##### `Name`

`AURAENABLED`

###### Signature

``` apex
public Name
```

###### Type

String

------------------------------------------------------------------------

##### `Phone`

`AURAENABLED`

###### Signature

``` apex
public Phone
```

###### Type

String

------------------------------------------------------------------------

##### `AgentPhone`

`AURAENABLED`

###### Signature

``` apex
public AgentPhone
```

###### Type

String

------------------------------------------------------------------------

##### `Messages`

`AURAENABLED`

###### Signature

``` apex
public Messages
```

###### Type

List\<Map\<String,String\>\>

------------------------------------------------------------------------

##### `objectApiName`

`AURAENABLED`

###### Signature

``` apex
public objectApiName
```

###### Type

String

------------------------------------------------------------------------

##### `Lead`

`AURAENABLED`

###### Signature

``` apex
public Lead
```

###### Type

String

------------------------------------------------------------------------

##### `Contact`

`AURAENABLED`

###### Signature

``` apex
public Contact
```

###### Type

String

------------------------------------------------------------------------

##### `Account`

`AURAENABLED`

###### Signature

``` apex
public Account
```

###### Type

String

------------------------------------------------------------------------

##### `PreviousQuakkerMessage`

`AURAENABLED`

###### Signature

``` apex
public PreviousQuakkerMessage
```

###### Type

String

------------------------------------------------------------------------

##### `IsActive`

`AURAENABLED`

###### Signature

``` apex
public IsActive
```

###### Type

Boolean

------------------------------------------------------------------------

##### `Unread`

`AURAENABLED`

###### Signature

``` apex
public Unread
```

###### Type

Boolean

# TextMessageEventHandler Class

This class is used to handle text messages processing and history.

**Group** Quakker

**Author** agatapucilowska

**Date** 24-04-2025

## Namespace

quakker

## Methods

### `handleEvents(events)`

Handles incoming SMS events

#### Signature

``` apex
public static void handleEvents(List<TextMessageService__e> events)
```

#### Parameters

  ----------------------------------------------------------------------------------------
  Name              Type                              Description
  ----------------- --------------------------------- ------------------------------------
  events            List\<TextMessageService\_\_e\>   List of TextMessageService\_\_e
                                                      events

  ----------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `handleInboundSMS(payload)`

Handles inbound SMS events

#### Signature

``` apex
private static void handleInboundSMS(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- -------------------------------------
  payload   String   The payload containing the SMS data

#### Return Type

**void**

------------------------------------------------------------------------

### `handleOutboundSMS(payload)`

Handles outbound SMS events

#### Signature

``` apex
private static void handleOutboundSMS(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- -------------------------------------
  payload   String   The payload containing the SMS data

#### Return Type

**void**

------------------------------------------------------------------------

### `publishSMSStatusEvent(sender, receiver, recordId, direction, error)`

Publishes an SMS status event

#### Signature

``` apex
private static void publishSMSStatusEvent(String sender, String receiver, String recordId, String direction, String error)
```

#### Parameters

  Name        Type     Description
  ----------- -------- ------------------------------------------------
  sender      String   The sender\'s phone number
  receiver    String   The receiver\'s phone number
  recordId    String   The record ID associated with the SMS
  direction   String   The direction of the SMS (inbound or outbound)
  error       String   Any error message associated with the SMS

#### Return Type

**void**

------------------------------------------------------------------------

### `handleBulkOutboundSMS(payload, reportId, source)`

Handles bulk outbound SMS events

#### Signature

``` apex
private static void handleBulkOutboundSMS(String payload, Id reportId, String source)
```

#### Parameters

  Name       Type     Description
  ---------- -------- --------------------------------------------
  payload    String   The payload containing the SMS data
  reportId   Id       The report ID associated with the bulk SMS
  source     String   The source of the SMS

#### Return Type

**void**

------------------------------------------------------------------------

### `getConfiguredProvider()`

Gets the configured SMS provider

#### Signature

``` apex
private static TextMessageProviderInterface getConfiguredProvider()
```

#### Return Type

**TextMessageProviderInterface**

TextMessageProviderInterface

# TextMessageHttpCalloutMock Class

`ISTEST`

Test class for TextMessageHttpCalloutMock

**Group** Quakker

**Author** katnyb

**Date** 03-03-2025

## Namespace

quakker

**Implements**

HttpCalloutMock

## Fields

### `statusCode`

#### Signature

``` apex
private statusCode
```

#### Type

Integer

------------------------------------------------------------------------

### `responseBody`

#### Signature

``` apex
private responseBody
```

#### Type

String

------------------------------------------------------------------------

### `isToken`

#### Signature

``` apex
private isToken
```

#### Type

Boolean

## Constructors

### `TextMessageHttpCalloutMock(statusCode, responseBody, isToken)`

Constructor for the mock

#### Signature

``` apex
public TextMessageHttpCalloutMock(Integer statusCode, String responseBody, Boolean isToken)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  statusCode        Integer           The HTTP status code to return

  responseBody      String            The response body to return

  isToken           Boolean           Whether this is a
                                      token/authentication call (adds
                                      cookie header)
  ------------------------------------------------------------------------

## Methods

### `respond(req)`

Implements the HttpCalloutMock interface

#### Signature

``` apex
global HTTPResponse respond(HTTPRequest req)
```

#### Parameters

  Name   Type          Description
  ------ ------------- ------------------
  req    HTTPRequest   The HTTP request

#### Return Type

**HTTPResponse**

HttpResponse The mocked HTTP response

------------------------------------------------------------------------

### `createDateraTokenSuccess()`

Creates a mock for successful Datera token retrieval

#### Signature

``` apex
public static TextMessageHttpCalloutMock createDateraTokenSuccess()
```

#### Return Type

**TextMessageHttpCalloutMock**

TextMessageHttpCalloutMock The configured mock

------------------------------------------------------------------------

### `createDateraSmsSendSuccess()`

Creates a mock for successful Datera SMS sending

#### Signature

``` apex
public static TextMessageHttpCalloutMock createDateraSmsSendSuccess()
```

#### Return Type

**TextMessageHttpCalloutMock**

TextMessageHttpCalloutMock The configured mock

------------------------------------------------------------------------

### `createPlayLoginSuccess()`

Creates a mock for successful Play login

#### Signature

``` apex
public static TextMessageHttpCalloutMock createPlayLoginSuccess()
```

#### Return Type

**TextMessageHttpCalloutMock**

TextMessageHttpCalloutMock The configured mock

------------------------------------------------------------------------

### `createPlaySmsSendSuccess()`

Creates a mock for successful Play SMS sending

#### Signature

``` apex
public static TextMessageHttpCalloutMock createPlaySmsSendSuccess()
```

#### Return Type

**TextMessageHttpCalloutMock**

TextMessageHttpCalloutMock The configured mock

------------------------------------------------------------------------

### `createErrorResponse()`

Creates a mock for an error response

#### Signature

``` apex
public static TextMessageHttpCalloutMock createErrorResponse()
```

#### Return Type

**TextMessageHttpCalloutMock**

TextMessageHttpCalloutMock The configured mock

------------------------------------------------------------------------

### `createDateraTokenError()`

Creates a mock for Datera token with error

#### Signature

``` apex
public static TextMessageHttpCalloutMock createDateraTokenError()
```

#### Return Type

**TextMessageHttpCalloutMock**

TextMessageHttpCalloutMock The configured mock

# TextMessageProviderD Class

Text message provider for sending text messages using the Callex SMS web
service.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

**Implements**

TextMessageProviderInterface

## Fields

### `token`

#### Signature

``` apex
private token
```

#### Type

String

------------------------------------------------------------------------

### `smsWebServiceEndpoint`

#### Signature

``` apex
private smsWebServiceEndpoint
```

#### Type

String

------------------------------------------------------------------------

### `authEndpoint`

#### Signature

``` apex
private authEndpoint
```

#### Type

String

------------------------------------------------------------------------

### `username`

#### Signature

``` apex
private username
```

#### Type

String

------------------------------------------------------------------------

### `password`

#### Signature

``` apex
private password
```

#### Type

String

## Constructors

### `TextMessageProviderD(endpoint, username, password)`

: Constructor for the TextMessageProviderD class.

#### Signature

``` apex
public TextMessageProviderD(String endpoint, String username, String password)
```

#### Parameters

  Name       Type     Description
  ---------- -------- -----------------------
  endpoint   String   Web service endpoint.
  username   String   Web service username.
  password   String   Web service password.

## Methods

### `sendTextMessage(msg)`

: Sends a text message.

#### Signature

``` apex
public SingleTextMessageWrapper sendTextMessage(SingleTextMessageWrapper msg)
```

#### Parameters

  ---------------------------------------------------------------------------------
  Name              Type                       Description
  ----------------- -------------------------- ------------------------------------
  msg               SingleTextMessageWrapper   SingleTextMessageWrapper containing
                                               the message details.

  ---------------------------------------------------------------------------------

#### Return Type

**SingleTextMessageWrapper**

:   SingleTextMessageWrapper containing the message details and the SMS
    ID or an error message.

------------------------------------------------------------------------

### `getToken()`

: Gets the authentication token.

#### Signature

``` apex
public AuthResponseWrapper getToken()
```

#### Return Type

**AuthResponseWrapper**

:   AirlineResponseWrapper containing the token or an error message.

------------------------------------------------------------------------

### `handleInboundSms(payload)`

: Handles an incoming text message for Datera provider.

#### Signature

``` apex
public TextMessageWrapper handleInboundSms(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- -------------------------------
  payload   String   The incoming message payload.

#### Return Type

**TextMessageWrapper**

:   The processed text message wrapper.

# TextMessageProviderFactory Class

Factory class for text message providers.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Methods

### `getProvider(providerName, settings)`

: Returns a text message provider based on the provider name.

#### Signature

``` apex
public static TextMessageProviderInterface getProvider(String providerName, ProviderIntegrationSettings__c settings)
```

#### Parameters

  -----------------------------------------------------------------------------------------
  Name              Type                               Description
  ----------------- ---------------------------------- ------------------------------------
  providerName      String                             The name of the provider.

  settings          ProviderIntegrationSettings\_\_c   The settings for the provider.
  -----------------------------------------------------------------------------------------

#### Return Type

**TextMessageProviderInterface**

:   The text message provider.

# TextMessageProviderInterface Interface

Interface for text message providers.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Methods

### `sendTextMessage(msg)`

: Sends a text message.

#### Signature

``` apex
public SingleTextMessageWrapper sendTextMessage(SingleTextMessageWrapper msg)
```

#### Parameters

  Name   Type                       Description
  ------ -------------------------- ---------------------------
  msg    SingleTextMessageWrapper   The text message to send.

#### Return Type

**SingleTextMessageWrapper**

:   The sent text message.

------------------------------------------------------------------------

### `getToken()`

: Gets an authorization token.

#### Signature

``` apex
public AuthResponseWrapper getToken()
```

#### Return Type

**AuthResponseWrapper**

:   The authorization response.

------------------------------------------------------------------------

### `handleInboundSms(payload)`

: Handles an incoming text message.

#### Signature

``` apex
public TextMessageWrapper handleInboundSms(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- ----------------------------------------------
  payload   String   The incoming request containing the message.

#### Return Type

**TextMessageWrapper**

:   The processed text message wrapper.

# TextMessageProviderP Class

Text message provider for sending text messages using Play web service.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

**Implements**

TextMessageProviderInterface

## Fields

### `sessionId`

#### Signature

``` apex
private sessionId
```

#### Type

String

------------------------------------------------------------------------

### `cookie`

#### Signature

``` apex
private cookie
```

#### Type

String

------------------------------------------------------------------------

### `endpoint`

#### Signature

``` apex
private endpoint
```

#### Type

String

------------------------------------------------------------------------

### `authEndpoint`

#### Signature

``` apex
private authEndpoint
```

#### Type

String

------------------------------------------------------------------------

### `username`

#### Signature

``` apex
private username
```

#### Type

String

------------------------------------------------------------------------

### `password`

#### Signature

``` apex
private password
```

#### Type

String

------------------------------------------------------------------------

### `DEFAULT_TIMEOUT`

#### Signature

``` apex
private static final DEFAULT_TIMEOUT
```

#### Type

Integer

------------------------------------------------------------------------

### `MAX_RETRY_COUNT`

#### Signature

``` apex
private static final MAX_RETRY_COUNT
```

#### Type

Integer

------------------------------------------------------------------------

### `RETRY_INTERVAL`

#### Signature

``` apex
private static final RETRY_INTERVAL
```

#### Type

Integer

------------------------------------------------------------------------

### `EXTERNAL_ID`

#### Signature

``` apex
private static final EXTERNAL_ID
```

#### Type

Integer

## Constructors

### `TextMessageProviderP(endpoint, username, password)`

: Constructor for the TextMessageProviderP class.

#### Signature

``` apex
public TextMessageProviderP(String endpoint, String username, String password)
```

#### Parameters

  Name       Type     Description
  ---------- -------- -----------------------
  endpoint   String   Web service endpoint.
  username   String   Web service username.
  password   String   Web service password.

## Methods

### `sendTextMessage(msg)`

: Sends a text message.

#### Signature

``` apex
public SingleTextMessageWrapper sendTextMessage(SingleTextMessageWrapper msg)
```

#### Parameters

  ---------------------------------------------------------------------------------
  Name              Type                       Description
  ----------------- -------------------------- ------------------------------------
  msg               SingleTextMessageWrapper   SingleTextMessageWrapper containing
                                               the message details.

  ---------------------------------------------------------------------------------

#### Return Type

**SingleTextMessageWrapper**

:   SingleTextMessageWrapper containing the message details and the SMS
    ID or an error message.

------------------------------------------------------------------------

### `getToken()`

: Logs in and gets the authentication token.

#### Signature

``` apex
public AuthResponseWrapper getToken()
```

#### Return Type

**AuthResponseWrapper**

:   An authentication response wrapper.

------------------------------------------------------------------------

### `handleInboundSms(payload)`

: Handles an incoming text message for Play provider.

#### Signature

``` apex
public TextMessageWrapper handleInboundSms(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- -------------
  payload   String   

#### Return Type

**TextMessageWrapper**

:   The processed text message wrapper.

------------------------------------------------------------------------

### `decodePlayMessage(payload)`

Decodes the Play provider payload and creates a TextMessageWrapper

#### Signature

``` apex
private TextMessageWrapper decodePlayMessage(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- ---------------------
  payload   String   The encoded payload

#### Return Type

**TextMessageWrapper**

TextMessageWrapper

------------------------------------------------------------------------

### `getDecryptionKey()`

Gets the decryption key from settings

#### Signature

``` apex
private String getDecryptionKey()
```

#### Return Type

**String**

String The decryption key

------------------------------------------------------------------------

### `cleanPhoneNumber(phoneNumber)`

Removes non-numeric characters from phone numbers

#### Signature

``` apex
private String cleanPhoneNumber(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- ---------------------------
  phoneNumber   String   The phone number to clean

#### Return Type

**String**

String

# TextMessageProviderV Class

Text message provider for sending text messages using VoIPstudio REST
API.

**Group** Quakker

**Author** katnyb

**Date** 26-03-2025

## Namespace

quakker

**Implements**

TextMessageProviderInterface

## Fields

### `endpoint`

#### Signature

``` apex
private endpoint
```

#### Type

String

------------------------------------------------------------------------

### `userToken`

#### Signature

``` apex
private userToken
```

#### Type

String

## Constructors

### `TextMessageProviderV(endpoint, userToken)`

: Constructor for the TextMessageProviderV class.

#### Signature

``` apex
public TextMessageProviderV(String endpoint, String userToken)
```

#### Parameters

  Name        Type     Description
  ----------- -------- ------------------------------------
  endpoint    String   REST API endpoint.
  userToken   String   User API token for authentication.

## Methods

### `sendTextMessage(msg)`

: Sends a text message via VoIPstudio REST API.

#### Signature

``` apex
public SingleTextMessageWrapper sendTextMessage(SingleTextMessageWrapper msg)
```

#### Parameters

  ---------------------------------------------------------------------------------
  Name              Type                       Description
  ----------------- -------------------------- ------------------------------------
  msg               SingleTextMessageWrapper   SingleTextMessageWrapper containing
                                               the message details.

  ---------------------------------------------------------------------------------

#### Return Type

**SingleTextMessageWrapper**

:   SingleTextMessageWrapper containing the message details and the SMS
    ID or an error message.

------------------------------------------------------------------------

### `handleInboundSms(payload)`

: Handles an incoming text message from VoIPstudio.

#### Signature

``` apex
public TextMessageWrapper handleInboundSms(String payload)
```

#### Parameters

  Name      Type     Description
  --------- -------- -------------
  payload   String   

#### Return Type

**TextMessageWrapper**

:   The processed text message wrapper.

------------------------------------------------------------------------

### `decodeVoIPstudioMessage(jsonBody)`

: Decodes a VoIPstudio message from JSON format.

#### Signature

``` apex
private TextMessageWrapper decodeVoIPstudioMessage(Map<String,Object> jsonBody)
```

#### Parameters

  Name       Type                   Description
  ---------- ---------------------- -----------------------
  jsonBody   Map\<String,Object\>   The parsed JSON body.

#### Return Type

**TextMessageWrapper**

:   A TextMessageWrapper containing the parsed message details.

------------------------------------------------------------------------

### `getToken()`

: Gets the authentication token (w przypadku VoIPstudio token jest
statyczny).

#### Signature

``` apex
public AuthResponseWrapper getToken()
```

#### Return Type

**AuthResponseWrapper**

:   An authentication response wrapper.

------------------------------------------------------------------------

### `cleanPhoneNumber(phoneNumber)`

: Helper method to clean phone numbers

#### Signature

``` apex
private String cleanPhoneNumber(String phoneNumber)
```

#### Parameters

  Name          Type     Description
  ------------- -------- ---------------------------
  phoneNumber   String   The phone number to clean

#### Return Type

**String**

:   Cleaned phone number

# TextMessagesBulkSender Class

This class is used to send text messages using the SOAP API.

**Group** Quakker

**Author** katnyb

**Date** 23-07-2024

## Namespace

quakker

**Implements**

Database.Batchable\<SingleTextMessageWrapper\>, Database.AllowsCallouts,
Database.Stateful

## Fields

### `messages`

#### Signature

``` apex
private messages
```

#### Type

List\<SingleTextMessageWrapper\>

------------------------------------------------------------------------

### `processedMessages`

#### Signature

``` apex
private processedMessages
```

#### Type

List\<SingleTextMessageWrapper\>

------------------------------------------------------------------------

### `failedMessages`

#### Signature

``` apex
private failedMessages
```

#### Type

List\<SingleTextMessageWrapper\>

------------------------------------------------------------------------

### `reportDetails`

#### Signature

``` apex
private reportDetails
```

#### Type

String

------------------------------------------------------------------------

### `reportId`

#### Signature

``` apex
private reportId
```

#### Type

Id

------------------------------------------------------------------------

### `MAX_FIELD_LENGTH`

#### Signature

``` apex
private static final MAX_FIELD_LENGTH
```

#### Type

Integer

------------------------------------------------------------------------

### `WHAT_ID_PREFIXES`

#### Signature

``` apex
private static final WHAT_ID_PREFIXES
```

#### Type

Set\<String\>

## Constructors

### `TextMessagesBulkSender(messages, reportId)`

Constructor.

#### Signature

``` apex
public TextMessagesBulkSender(List<SingleTextMessageWrapper> messages, Id reportId)
```

#### Parameters

  -----------------------------------------------------------------------------------------
  Name              Type                               Description
  ----------------- ---------------------------------- ------------------------------------
  messages          List\<SingleTextMessageWrapper\>   List of text messages to send.

  reportId          Id                                 Id of the report to update with the
                                                       results.
  -----------------------------------------------------------------------------------------

## Methods

### `start(bc)`

Starts the batch job.

#### Signature

``` apex
public List<SingleTextMessageWrapper> start(Database.BatchableContext bc)
```

#### Parameters

  Name   Type                        Description
  ------ --------------------------- --------------------
  bc     Database.BatchableContext   Batchable context.

#### Return Type

**List\<SingleTextMessageWrapper\>**

List of text messages to send.

------------------------------------------------------------------------

### `execute(bc, scope)`

Executes the batch job.

#### Signature

``` apex
public void execute(Database.BatchableContext bc, List<SingleTextMessageWrapper> scope)
```

#### Parameters

  -----------------------------------------------------------------------------------------
  Name              Type                               Description
  ----------------- ---------------------------------- ------------------------------------
  bc                Database.BatchableContext          Batchable context.

  scope             List\<SingleTextMessageWrapper\>   List of text messages to send.
  -----------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `finish(bc)`

Finishes the batch job.

#### Signature

``` apex
public void finish(Database.BatchableContext bc)
```

#### Parameters

  Name   Type                        Description
  ------ --------------------------- --------------------
  bc     Database.BatchableContext   Batchable context.

#### Return Type

**void**

------------------------------------------------------------------------

### `createTasksForSentMessages(processedMessages)`

Creates tasks for sent messages.

#### Signature

``` apex
private void createTasksForSentMessages(List<SingleTextMessageWrapper> processedMessages)
```

#### Parameters

  -------------------------------------------------------------------------------------------
  Name                Type                               Description
  ------------------- ---------------------------------- ------------------------------------
  processedMessages   List\<SingleTextMessageWrapper\>   List of processed messages.

  -------------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `truncateString(input, maxLength)`

Truncates a string to the specified maximum length

#### Signature

``` apex
private String truncateString(String input, Integer maxLength)
```

#### Parameters

  Name        Type      Description
  ----------- --------- -------------------------------------
  input       String    String to truncate
  maxLength   Integer   Maximum length of the output string

#### Return Type

**String**

Truncated string

------------------------------------------------------------------------

### `updateQuakkerTextMessageReport()`

Updates the QuakkerTextMessageReport with the results of the text
message sending.

#### Signature

``` apex
private void updateQuakkerTextMessageReport()
```

#### Return Type

**void**

------------------------------------------------------------------------

### `splitReportIfNeeded(mainReport, successfulDetails, failedDetails)`

Splits the report into multiple reports if the details are too long.

#### Signature

``` apex
private List<QuakkerTextMessageReport__c> splitReportIfNeeded(QuakkerTextMessageReport__c mainReport, String successfulDetails, String failedDetails)
```

#### Parameters

  Name                Type                            Description
  ------------------- ------------------------------- ---------------------------------
  mainReport          QuakkerTextMessageReport\_\_c   Main report to update.
  successfulDetails   String                          Details of successful messages.
  failedDetails       String                          Details of failed messages.

#### Return Type

\*\*List\<QuakkerTextMessageReport\_\_c\>\*\*

List of reports.

------------------------------------------------------------------------

### `logFailedSends(failedMessages)`

Logs failed SMS sends.

#### Signature

``` apex
private void logFailedSends(List<SingleTextMessageWrapper> failedMessages)
```

#### Parameters

  -----------------------------------------------------------------------------------------
  Name              Type                               Description
  ----------------- ---------------------------------- ------------------------------------
  failedMessages    List\<SingleTextMessageWrapper\>   List of failed messages.

  -----------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `enqueueBulkTextMessage(messages, reportId)`

Enqueues a batch job to send a list of text messages.

#### Signature

``` apex
public static void enqueueBulkTextMessage(List<SingleTextMessageWrapper> messages, Id reportId)
```

#### Parameters

  -----------------------------------------------------------------------------------------
  Name              Type                               Description
  ----------------- ---------------------------------- ------------------------------------
  messages          List\<SingleTextMessageWrapper\>   List of text messages to send.

  reportId          Id                                 Id of the report to update with the
                                                       results.
  -----------------------------------------------------------------------------------------

#### Return Type

**void**

# TextMessageService Class

Service class for text messages.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Fields

### `provider`

#### Signature

``` apex
private static provider
```

#### Type

TextMessageProviderInterface

------------------------------------------------------------------------

### `providerSettings`

#### Signature

``` apex
private static providerSettings
```

#### Type

ProviderIntegrationSettings\_\_c

------------------------------------------------------------------------

### `providerSettingsCache`

#### Signature

``` apex
private static providerSettingsCache
```

#### Type

Map\<String,ProviderIntegrationSettings\_\_c\>

------------------------------------------------------------------------

### `globalAppSettings`

#### Signature

``` apex
private static globalAppSettings
```

#### Type

QuakkerAppSettings\_\_c

------------------------------------------------------------------------

### `globalAppSettingsQueried`

#### Signature

``` apex
private static globalAppSettingsQueried
```

#### Type

Boolean

------------------------------------------------------------------------

### `useTestMocks`

`TESTVISIBLE`

#### Signature

``` apex
private static useTestMocks
```

#### Type

Boolean

------------------------------------------------------------------------

### `mockProviderSettings`

`TESTVISIBLE`

#### Signature

``` apex
private static mockProviderSettings
```

#### Type

ProviderIntegrationSettings\_\_c

------------------------------------------------------------------------

### `bypassTestCheck`

`TESTVISIBLE`

#### Signature

``` apex
private static bypassTestCheck
```

#### Type

Boolean

------------------------------------------------------------------------

### `mockFeatureEnabled`

`TESTVISIBLE`

#### Signature

``` apex
private static mockFeatureEnabled
```

#### Type

Boolean

## Methods

### `setProviderForTest(testProvider)`

`TESTVISIBLE`

:   For testing purposes only - allows setting a mock provider.

#### Signature

``` apex
private static void setProviderForTest(TextMessageProviderInterface testProvider)
```

#### Parameters

  -------------------------------------------------------------------------------------
  Name              Type                           Description
  ----------------- ------------------------------ ------------------------------------
  testProvider      TextMessageProviderInterface   The mock provider to use for
                                                   testing.

  -------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `setProviderSettingsForTest(mockSettings)`

`TESTVISIBLE`

:   For testing purposes only - allows mocking the metadata query.

#### Signature

``` apex
private static void setProviderSettingsForTest(ProviderIntegrationSettings__c mockSettings)
```

#### Parameters

  -----------------------------------------------------------------------------------------
  Name              Type                               Description
  ----------------- ---------------------------------- ------------------------------------
  mockSettings      ProviderIntegrationSettings\_\_c   The mock settings to use for
                                                       testing.

  -----------------------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `resetForTest()`

`TESTVISIBLE`

:   For testing purposes only - resets all static variables

#### Signature

``` apex
private static void resetForTest()
```

#### Return Type

**void**

------------------------------------------------------------------------

### `getProviderSettings(providerName)`

`TESTVISIBLE`

:   Retrieves provider settings based on provider name.

#### Signature

``` apex
private static ProviderIntegrationSettings__c getProviderSettings(String providerName)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  providerName      String            The name of the provider to retrieve
                                      settings for.

  ------------------------------------------------------------------------

#### Return Type

\*\*ProviderIntegrationSettings\_\_c\*\*

:   The provider settings metadata record.

------------------------------------------------------------------------

### `initialize()`

: Initializes the text message service.

#### Signature

``` apex
public static void initialize()
```

#### Return Type

**void**

------------------------------------------------------------------------

### `sendTextMessage(msg)`

: Sends a text message.

#### Signature

``` apex
public static SingleTextMessageWrapper sendTextMessage(SingleTextMessageWrapper msg)
```

#### Parameters

  Name   Type                       Description
  ------ -------------------------- ---------------------------
  msg    SingleTextMessageWrapper   The text message to send.

#### Return Type

**SingleTextMessageWrapper**

:   The sent text message.

------------------------------------------------------------------------

### `getToken()`

: Gets an authorization token.

#### Signature

``` apex
public static AuthResponseWrapper getToken()
```

#### Return Type

**AuthResponseWrapper**

:   An authorization response.

## Classes

### TextMessageServiceException Class

# TextMessageSingleInvocable Class

Invocable method for sending a single SMS message.

**Group** Quakker

**Author** katnyb

**Date** 22-10-2024

## Namespace

quakker

## Fields

### `WHAT_ID_PREFIXES`

#### Signature

``` apex
private static final WHAT_ID_PREFIXES
```

#### Type

Set\<String\>

## Methods

### `sendSingleSMS(requestList)`

`INVOCABLEMETHOD`

Sends a single SMS message.

#### Signature

``` apex
public static List<SingleSMSResult> sendSingleSMS(List<SingleSMSRequest> requestList)
```

#### Parameters

  ---------------------------------------------------------------------------------
  Name              Type                       Description
  ----------------- -------------------------- ------------------------------------
  requestList       List\<SingleSMSRequest\>   List of SingleSMSRequest objects.

  ---------------------------------------------------------------------------------

#### Return Type

**List\<SingleSMSResult\>**

List of SingleSMSResult objects.

## Classes

### SingleSMSRequest Class

Wrapper class for single text message.

#### Fields

##### `message`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public message
```

###### Type

String

------------------------------------------------------------------------

##### `sender`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public sender
```

###### Type

String

------------------------------------------------------------------------

##### `receiver`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public receiver
```

###### Type

String

------------------------------------------------------------------------

##### `recordId`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public recordId
```

###### Type

String

### SingleSMSResult Class

Wrapper class for single text message.

#### Fields

##### `smsId`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public smsId
```

###### Type

String

------------------------------------------------------------------------

##### `success`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public success
```

###### Type

Boolean

------------------------------------------------------------------------

##### `errorMessage`

`INVOCABLEVARIABLE`

###### Signature

``` apex
public errorMessage
```

###### Type

String

# TextMessageTestUtils Class

`ISTEST`

Utility class for creating test data for Text Message related tests

**Group** Quakker

**Author** katnyb

**Date** 03-03-2025

## Namespace

quakker

## Methods

### `createGlobalSettings(provider)`

Creates global application settings with specified provider

#### Signature

``` apex
public static QuakkerAppSettings__c createGlobalSettings(String provider)
```

#### Parameters

  Name       Type     Description
  ---------- -------- ------------------------------
  provider   String   The SMS provider name to set

#### Return Type

\*\*QuakkerAppSettings\_\_c\*\*

QuakkerAppSettings\_\_c The created settings record

------------------------------------------------------------------------

### `createTestAccount()`

Creates a test account with phone number

#### Signature

``` apex
public static Account createTestAccount()
```

#### Return Type

**Account**

Account The created account

------------------------------------------------------------------------

### `createTestContact()`

Creates a test contact with phone number

#### Signature

``` apex
public static Contact createTestContact()
```

#### Return Type

**Contact**

Contact The created contact

------------------------------------------------------------------------

### `createTestLead()`

Creates a test lead with phone number

#### Signature

``` apex
public static Lead createTestLead()
```

#### Return Type

**Lead**

Lead The created lead

------------------------------------------------------------------------

### `createTestReport()`

Creates a test report

#### Signature

``` apex
public static QuakkerTextMessageReport__c createTestReport()
```

#### Return Type

\*\*QuakkerTextMessageReport\_\_c\*\*

QuakkerTextMessageReport\_\_c The created report

------------------------------------------------------------------------

### `createTestUser(phone)`

Creates a test user with specified phone

#### Signature

``` apex
public static User createTestUser(String phone)
```

#### Parameters

  Name    Type     Description
  ------- -------- ----------------------------------------
  phone   String   The phone number to assign to the user

#### Return Type

**User**

User The created user

------------------------------------------------------------------------

### `createTestTextMessage(personPhone, agentPhone, personId, personName, objectApiName)`

Creates a test text message record

#### Signature

``` apex
public static QuakkerTextMessage__c createTestTextMessage(String personPhone, String agentPhone, Id personId, String personName, String objectApiName)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  personPhone       String            The person\'s phone number

  agentPhone        String            The agent\'s phone number

  personId          Id                The ID of the person (contact, lead,
                                      account)

  personName        String            The name of the person

  objectApiName     String            The API name of the object (Contact,
                                      Lead, Account)
  ------------------------------------------------------------------------

#### Return Type

\*\*QuakkerTextMessage\_\_c\*\*

QuakkerTextMessage\_\_c The created text message

------------------------------------------------------------------------

### `createTextMessageWrapper(id, agentPhone, personPhone, message, direction)`

Creates a TextMessageWrapper instance for testing

#### Signature

``` apex
public static TextMessageWrapper createTextMessageWrapper(String id, String agentPhone, String personPhone, String message, String direction)
```

#### Parameters

  Name          Type     Description
  ------------- -------- ---------------------------------------------
  id            String   The SMS ID
  agentPhone    String   The agent\'s phone number
  personPhone   String   The person\'s phone number
  message       String   The message text
  direction     String   The message direction (Inbound or Outbound)

#### Return Type

**TextMessageWrapper**

TextMessageWrapper The created wrapper

------------------------------------------------------------------------

### `createMockProviderSettings(providerName)`

Creates a mock provider settings metadata record

#### Signature

``` apex
public static ProviderIntegrationSettings__c createMockProviderSettings(String providerName)
```

#### Parameters

  Name           Type     Description
  -------------- -------- --------------------------
  providerName   String   The name of the provider

#### Return Type

\*\*ProviderIntegrationSettings\_\_c\*\*

ProviderIntegrationSettings\_\_c A mock provider settings record

------------------------------------------------------------------------

### `createSingleTextMessageWrapper(sender, receiver, message, recordId)`

Creates a SingleTextMessageWrapper instance for testing

#### Signature

``` apex
public static SingleTextMessageWrapper createSingleTextMessageWrapper(String sender, String receiver, String message, String recordId)
```

#### Parameters

  Name       Type     Description
  ---------- -------- -----------------------
  sender     String   The sender phone
  receiver   String   The receiver phone
  message    String   The message text
  recordId   String   The related record ID

#### Return Type

**SingleTextMessageWrapper**

SingleTextMessageWrapper The created wrapper

# TextMessageWrapper Class

Wrapper class for text messages.

**Group** Quakker

**Author** katnyb

**Date** 23-07-2024

## Namespace

quakker

## Properties

### `id`

#### Signature

``` apex
public id
```

#### Type

String

------------------------------------------------------------------------

### `agentPhoneNumber`

#### Signature

``` apex
public agentPhoneNumber
```

#### Type

String

------------------------------------------------------------------------

### `agentId`

#### Signature

``` apex
public agentId
```

#### Type

String

------------------------------------------------------------------------

### `personPhoneNumber`

#### Signature

``` apex
public personPhoneNumber
```

#### Type

String

------------------------------------------------------------------------

### `personObject`

#### Signature

``` apex
public personObject
```

#### Type

String

------------------------------------------------------------------------

### `personName`

#### Signature

``` apex
public personName
```

#### Type

String

------------------------------------------------------------------------

### `personId`

#### Signature

``` apex
public personId
```

#### Type

String

------------------------------------------------------------------------

### `message`

#### Signature

``` apex
public message
```

#### Type

String

------------------------------------------------------------------------

### `timestamp`

#### Signature

``` apex
public timestamp
```

#### Type

String

------------------------------------------------------------------------

### `direction`

#### Signature

``` apex
public direction
```

#### Type

String

# UserDetailsController Class

Controller class that provides user details for Lightning components.

**Group** Quakker

**Author** lukClorce

**Date** 27-03-2025

## Namespace

quakker

## Methods

### `getUserDetails()`

`AURAENABLED`

Retrieves details of the current authenticated user

#### Signature

``` apex
public static Map<String,String> getUserDetails()
```

#### Return Type

**Map\<String,String\>**

Map\<String, String\> A map containing user details with keys:,\[object
Object\], - email: User\'s email address,\[object Object\], - username:
User\'s Salesforce username,\[object Object\], - first_name: User\'s
first name,\[object Object\], - last_name: User\'s last name,\[object
Object\], - org_instance: Organization\'s instance URL

#### Throws

System: .NoAccessException If the current user doesn\'t have access to
required User fields

# Utils Class

Utility class for apex classes

**Group** Quakker

**Author** katnyb

**Date** 26-09-2024

## Namespace

quakker

## Fields

### `testFeatureEnabled`

`TESTVISIBLE`

Test flag to control feature enablement in tests

#### Signature

``` apex
private static testFeatureEnabled
```

#### Type

Boolean

------------------------------------------------------------------------

### `useTestValues`

`TESTVISIBLE`

Test flag to indicate if we\'re using test values

#### Signature

``` apex
private static useTestValues
```

#### Type

Boolean

## Methods

### `handleThrowCustomException(message)`

Method to throw custom apex exception

#### Signature

``` apex
public static void handleThrowCustomException(String message)
```

#### Parameters

  Name      Type     Description
  --------- -------- ---------------
  message   String   Error message

#### Return Type

**void**

void

------------------------------------------------------------------------

### `setTestFeatureEnabled(enabled)`

`TESTVISIBLE`

Sets the feature enabled flag for testing

#### Signature

``` apex
public static void setTestFeatureEnabled(Boolean enabled)
```

#### Parameters

  Name      Type      Description
  --------- --------- ------------------------------------------------
  enabled   Boolean   Whether the feature should be enabled in tests

#### Return Type

**void**

------------------------------------------------------------------------

### `resetTestValues()`

`TESTVISIBLE`

Resets test flags

#### Signature

``` apex
public static void resetTestValues()
```

#### Return Type

**void**

------------------------------------------------------------------------

### `handleExceptionForAura(ex)`

Method to handle exception for Aura

#### Signature

``` apex
public static AuraHandledException handleExceptionForAura(Exception ex)
```

#### Parameters

  Name   Type        Description
  ------ ----------- -------------
  ex     Exception   

#### Return Type

**AuraHandledException**

AuraHandledException

------------------------------------------------------------------------

### `handleCheckFeature(featureName)`

Method to check feature availability

#### Signature

``` apex
public static Boolean handleCheckFeature(String featureName)
```

#### Parameters

  Name          Type     Description
  ------------- -------- --------------
  featureName   String   Feature name

#### Return Type

**Boolean**

Boolean

## Classes

### CustomApexException Class

Custom exception class

# VoipstudioIntegrationController Class

Controller class that creates a trial account in VoipStudio and manages
user credentials.

**Group** Quakker

**Author** lukClorce

**Date** 27-03-2025

## Namespace

quakker

## Methods

### `createTrialAccount(firstName, lastName, email, password, orgInstance)`

`AURAENABLED`

Creates a trial account in VoipStudio.

#### Signature

``` apex
public static VoipStudioResponseWrapper createTrialAccount(String firstName, String lastName, String email, String password, String orgInstance)
```

#### Parameters

  Name          Type     Description
  ------------- -------- -------------------------------------
  firstName     String   The first name of the user.
  lastName      String   The last name of the user.
  email         String   The email address of the user.
  password      String   The password for the trial account.
  orgInstance   String   The organization instance.

#### Return Type

**VoipStudioResponseWrapper**

VoipStudioResponseWrapper The response from the VoipStudio API.

#### Throws

AuraHandledException: If there is an error during the account creation
process.

------------------------------------------------------------------------

### `getVoipStudioApiCredentials()`

`AURAENABLED`

Retrieves the VoipStudio API credentials from custom metadata.

#### Signature

``` apex
public static Map<String,String> getVoipStudioApiCredentials()
```

#### Return Type

**Map\<String,String\>**

Map\<String, String\> A map containing the API token and endpoint.

#### Throws

AuraHandledException: If the API settings are not found or incomplete.

System: .NoAccessException If the custom metadata type is not
accessible.

------------------------------------------------------------------------

### `updateUserCredentials(userToken)`

`AURAENABLED`

Updates the user\'s VoipStudio integration settings with the provided
email, password, and user token.

#### Signature

``` apex
public static Boolean updateUserCredentials(String userToken)
```

#### Parameters

  Name        Type     Description
  ----------- -------- --------------------------------------------
  userToken   String   The user token for the VoipStudio account.

#### Return Type

**Boolean**

Boolean True if the update was successful, false otherwise.

#### Throws

AuraHandledException: If there is an error during the update process.

System: .NoAccessException If the ProviderIntegrationSettings\_\_c
object is not accessible.

------------------------------------------------------------------------

### `getCountryCode()`

#### Signature

``` apex
public static String getCountryCode()
```

#### Return Type

**String**

# VoipStudioQueuable Class

Queueable class for handling VoipStudio user operations such as saving
user data

**Group** Quakker

**Author** lukClorce

**Date** 27-03-2025

## Namespace

quakker

**Implements**

Queueable, Database.AllowsCallouts

## Fields

### `email`

#### Signature

``` apex
private email
```

#### Type

String

------------------------------------------------------------------------

### `password`

#### Signature

``` apex
private password
```

#### Type

String

------------------------------------------------------------------------

### `userToken`

#### Signature

``` apex
private userToken
```

#### Type

String

------------------------------------------------------------------------

### `IS_TEST`

#### Signature

``` apex
private static final IS_TEST
```

#### Type

Boolean

## Constructors

### `VoipStudioQueuable(email, userToken)`

Constructor to initialize the VoipStudio queueable job with user
credentials

#### Signature

``` apex
public VoipStudioQueuable(String email, String userToken)
```

#### Parameters

  Name        Type     Description
  ----------- -------- --------------------------------------
  email       String   User\'s email address
  userToken   String   Authentication token from VoipStudio

## Methods

### `execute(context)`

Execute method required by the Queueable interface. Saves user data to
custom settings and initiates a password reset operation.

#### Signature

``` apex
public void execute(QueueableContext context)
```

#### Parameters

  -------------------------------------------------------------------------
  Name              Type               Description
  ----------------- ------------------ ------------------------------------
  context           QueueableContext   The QueueableContext provided by the
                                       system when the job executes

  -------------------------------------------------------------------------

#### Return Type

**void**

------------------------------------------------------------------------

### `saveUserDataToCustomSetting()`

Saves VoipStudio user credentials to custom settings for the current
user

#### Signature

``` apex
private void saveUserDataToCustomSetting()
```

#### Return Type

**void**

#### Throws

System: .NoAccessException If the user does not have access to required
fields

AuraHandledException: When an error occurs during the upsert operation

------------------------------------------------------------------------

### `resetPassword(email)`

`FUTURE`

Asynchronously sends a request to the VoipStudio API to reset the
user\'s password

**Future**

Annotated with

**Future**

(Callout=true) to allow asynchronous API callouts

#### Signature

``` apex
private static void resetPassword(String email)
```

#### Parameters

  ------------------------------------------------------------------------
  Name              Type              Description
  ----------------- ----------------- ------------------------------------
  email             String            The email address of the user whose
                                      password needs to be reset

  ------------------------------------------------------------------------

#### Return Type

**void**

# VoipStudioResponseWrapper Class

`SUPPRESSWARNINGS`

Wrapper class for VoipStudio API responses.

**Group** Quakker

**Author** lukClorce

**Date** 27-03-2025

## Namespace

quakker

## Properties

### `success`

`AURAENABLED`

#### Signature

``` apex
public success
```

#### Type

Boolean

------------------------------------------------------------------------

### `message`

`AURAENABLED`

#### Signature

``` apex
public message
```

#### Type

String

------------------------------------------------------------------------

### `data`

`AURAENABLED`

#### Signature

``` apex
public data
```

#### Type

VoipStudioData

------------------------------------------------------------------------

### `errors`

`AURAENABLED`

#### Signature

``` apex
public errors
```

#### Type

List\<ValidationError\>

------------------------------------------------------------------------

### `links`

`AURAENABLED`

#### Signature

``` apex
public links
```

#### Type

Map\<String,Object\>

## Constructors

### `VoipStudioResponseWrapper()`

Constructor initializing default values.

#### Signature

``` apex
public VoipStudioResponseWrapper()
```

## Methods

### `getUserTokenFromResponse()`

Retrieves the user token from the response data.

#### Signature

``` apex
public String getUserTokenFromResponse()
```

#### Return Type

**String**

The user token.

------------------------------------------------------------------------

### `getValidationErrorMessage()`

Constructs a validation error message from the list of errors.

#### Signature

``` apex
public String getValidationErrorMessage()
```

#### Return Type

**String**

A string containing all validation error messages.

## Classes

### VoipStudioData Class

Inner class representing detailed data of the response.

#### Properties

##### `locale`

`AURAENABLED`

###### Signature

``` apex
public locale
```

###### Type

String

------------------------------------------------------------------------

##### `id`

`AURAENABLED`

###### Signature

``` apex
public id
```

###### Type

Integer

------------------------------------------------------------------------

##### `name`

`AURAENABLED`

###### Signature

``` apex
public name
```

###### Type

String

------------------------------------------------------------------------

##### `address`

`AURAENABLED`

###### Signature

``` apex
public address
```

###### Type

String

------------------------------------------------------------------------

##### `postcode`

`AURAENABLED`

###### Signature

``` apex
public postcode
```

###### Type

String

------------------------------------------------------------------------

##### `city`

`AURAENABLED`

###### Signature

``` apex
public city
```

###### Type

String

------------------------------------------------------------------------

##### `state`

`AURAENABLED`

###### Signature

``` apex
public state
```

###### Type

String

------------------------------------------------------------------------

##### `country`

`AURAENABLED`

###### Signature

``` apex
public country
```

###### Type

String

------------------------------------------------------------------------

##### `timezone`

`AURAENABLED`

###### Signature

``` apex
public timezone
```

###### Type

String

------------------------------------------------------------------------

##### `area_code`

`AURAENABLED`

###### Signature

``` apex
public area_code
```

###### Type

String

------------------------------------------------------------------------

##### `is_confirmed`

`AURAENABLED`

###### Signature

``` apex
public is_confirmed
```

###### Type

Boolean

------------------------------------------------------------------------

##### `language`

`AURAENABLED`

###### Signature

``` apex
public language
```

###### Type

String

------------------------------------------------------------------------

##### `currency_iso`

`AURAENABLED`

###### Signature

``` apex
public currency_iso
```

###### Type

String

------------------------------------------------------------------------

##### `status`

`AURAENABLED`

###### Signature

``` apex
public status
```

###### Type

String

------------------------------------------------------------------------

##### `trial_day_left`

`AURAENABLED`

###### Signature

``` apex
public trial_day_left
```

###### Type

Integer

------------------------------------------------------------------------

##### `user_id`

`AURAENABLED`

###### Signature

``` apex
public user_id
```

###### Type

Integer

------------------------------------------------------------------------

##### `user_token`

`AURAENABLED`

###### Signature

``` apex
public user_token
```

###### Type

String

### ValidationError Class

Inner class representing a validation error.

#### Properties

##### `field`

`AURAENABLED`

###### Signature

``` apex
public field
```

###### Type

String

------------------------------------------------------------------------

##### `message`

`AURAENABLED`

###### Signature

``` apex
public message
```

###### Type

String

------------------------------------------------------------------------

##### `code`

`AURAENABLED`

###### Signature

``` apex
public code
```

###### Type

String

#### Constructors

##### `ValidationError(field, message, code)`

Constructor initializing the validation error fields.

###### Signature

``` apex
public ValidationError(String field, String message, String code)
```

###### Parameters

  Name      Type     Description
  --------- -------- -------------
  field     String   
  message   String   
  code      String   
