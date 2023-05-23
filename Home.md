### Contracts
here follows the contracts for the API

### Interfaces 
ILoginRequest 
```
ILoginRequest: {
	email: "user@gmail.com",
	firstName: "first_name",
	last_name: "last_name",
	picture: "image_URL",
}
```

ILoginResponse
```ILoginResponse: {
	status: eStatus
}
```

Ilocation
```ILocation:{
	Longitudes: Number
	Latitudes: Number
}
```

IEvent 
```
IEvent:{
	Name: String,
	Location: ILocation,
	Category: String,
	StartTime: Time, //remove
	EndTime: Time,  //remove
	StartDate: DateTime,
	EndDate: DateTime,
}
```

IFilterEvent
```
IFilter:{
	Name: String | undefined | null,
	Location: ILocation | undefinde | null,
	Category: String | undefined | null,
	StartDate: DateTime | undefined |null,
	EndDate: DateTime | undefined | null,
}
```

IUser
```
IUser:{
	Email: String 
	FirstName: String
	LastName: String | undefined | null 
	photo : String | undefined | null  
	Number: String (remove everywhere)
	Role: String
}
```

enumStatus
```
enum eStatus:{
	SUCCESS = "success",
	FAILURE= "failure",
}
```

### Login/register
Viewer_login: endpoint

request:
```
IviewerloginRequest: {
	request: ILoginRequest
}
```

response:
```
IviewerloginResponse: {
	response: ILoginResponse
}
```

Admin_login: endpoint 

request:
```
IAdminloginRequest: {
	request: ILoginRequest
}
```

response:
```
IAdminloginResponse: {
	response: ILoginResponse
}
```

Manger_login: endpoint

request:

```
IManagerloginRequest: {
	request: ILoginRequest
}
```

response:

```
IManagerloginResponse: {
	response: ILoginResponse
}
```

### Viewer: view events
getAllViewerLocalEvents: ednpoint

request

```
IgetAllViewerLocalEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

responce

```
IgetAllViewerLocalEventsResponse:{
	Events: IEvent[] | undefined | null,
}
```

getAllViewerGlobalEvents: endpoint

request:

```
IgetAllViewerGlobalEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

response

```
IgetAllViewerGlobalEventsResponse:{
	Events: IEvent[] | undefined | null,
}
```

requestAccessToEvent: endpoint 

request

```
IrequestAccessToEventReqest:{
	UserEmail: "userEmail@mail.com",
	eventId: 1234
}
```

response

```
IrequestAccessToEventResponse:{
	status: "success"
}

```

### Manager: Dashboard

getAllManagerEvents: endpoint

request:

```
IgetAllManagerEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

response

```
IgetAllManagerEventsResponse:{
	Events: IEvent[] | undefined | null,
}
```

updateEventDetails: endpoint

request:

```
IupdateEventDetailsRequest:{
	EventId: 1234,
	EventDetails: IEvent,
}
```

response:

```
IupdateEventDetailsResponse:{
	status: eStatus.SUCCESS
}
```

sendEventInvite: endpoint

request:

```
IsendEventInviteRequest:{
	ManagerEmail: "manager@gmail.com",
	reveiverEmail: "receiver@gmail.com",
}
```

response:

```
IsendEventInviteResponse:{
	status: eStatus.SUCCESS
}
```

updateViewRequest: endpoint

request:

```
IupdateViewRequestRequest:{
	ManagerEmail: "manager@gmail.com",
	reveiverEmail: "receiver@gmail.com",
	action: "accept"
}
```

reqponse

```
IupdateViewRequestResponse:{
	status: eStatus.SUCCESS
}
```

createEventRequest: endpoint  

request

```
IcreateEventRequest:{
	ManagerEmail: "manager@gmail.com",
	Event: IEvent
}
```

response:

```
IcreateEventResponse: {
	status: eStatus.SUCCESS
}
```

### Manager: View Events

getAllManagerPastEvents

request:

```
IgetAllManagerPastEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

response:

```
IgetAllManagerPastEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

### Admin: Dashboard

updateManagerRequest: endpoint

request:

```
IupdateManagerRequestRequest:{
	AdminEmail: "manager@gmail.com",
	reveiverEmail: "receiver@gmail.com",
	action: "azccept"
}
```

response:

```
IupdateManagerRequestResponse:{
	status: eStatus.SUCCESS
}
```

getAllPastGlobalEvents: endpoint

request:

```
IgetAllPastGlobalEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

response

```
IgetAllPastGlobalEventsResponse:{
	Events: IEvent[] | undefined | null,
}
```

getAllCurrentGlobalEvents: endpoint

request

```
IgetAllCurrentGlobalEventsRequest:{
	UserEmail: "userEmail@mail.com",
}
```

response

```
IgetAllCurrentGlobalEventsResponse:{
	Events: IEvent[] | undefined | null,
}
```

### Admin: Manage Access

getAllUsers

request

```
IgetAllUsersRequest:{
	AdminEmail: "Admin@gmail.com",
	Type: "Viewer" | "Manager",
}
```

response

```
IgetAllUsersResponse:{
	users: IUser[],
}
```

updateRole: endpoint 

request

```
IupdateRoleRequest:{
	AdminEmail: "Admin@gmail.com",
	UserEmail: "User@gmail.com",
	UpdateRole: "viewer",
}
```

response

```
IupdateRoleResponse:{
	status: "success",
}
```