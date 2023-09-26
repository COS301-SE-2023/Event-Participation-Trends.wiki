### Important notes
1. Many endpoints used data passed to them through a jwt to extract things like email addresses ext. Hence ensure that a valid jwt is provided in a header to the API.  
2. All endpoints are guarded by a CSRF token that must be passed to the endpoints being called.  
3. All endpoints have Rolebased Authentication Active as such the requester must have the specified Role to access the endpoints.  

## User related Endpoints
These endpoints pertain to the system users.

### getAllUsers
Method: GET  
Path: api/user/getAllUsers  
Query Parameters: None  
Role: ADMIN  
Use: Retuns an array of all users ,of all roles, in the system.  
__Response__
```
{
    "users": [
        {
            "_id": "ExampleId",
            "Role": "viewer",
            "FirstName": "Mike",
            "LastName": "Miker",
            "Email": "example@gmail.co.za",
            "createdAt": "2023-06-07T16:21:41.455Z",
            "updatedAt": "2023-06-07T16:21:41.455Z",
            "__v": 0
        },...
    ]
}
```
### updateUserRole
Method: POST  
Path: api/user/updateUserRole  
Role: ADMIN  
Use: Used to update a user's role, using their email.  
__Request__  
Note: UpdatedRole == 'manager' | 'viewer' | 'admin', status == "success" | "failure"
```
{
    "update":
        {
            "UserEmail": "Example@gmail.com",
            "UpdatedRole": "manager",
        }
}
```
__Response__
```
{
    "status": "success"
}
```
### getRole
Method: GET  
Path: api/user/getRole  
Role: VIEWER  
Query Parameters: None   
Use: used to get a users role.    
__Response__  
Note: userRole == 'manager' | 'viewer' | 'admin' 
```
{
    "userRole": "manager"
}
```

### getUserName
Method: GET  
Path: api/user/getUserName  
Role: VIEWER  
Query Parameters: None  
Use: Used to get a users username, as registered in their google account.  
__Response__
```
{
    "username": "ExampleUserName"
}
```

### getProfilePicUrl
Method: GET  
Path: api/user/getProfilePicUrl  
Role: VIEWER  
Query Parameters: None  
Use: Used to get a url to a users profile image, as registered in their google account.  
__Response__
```
{
    "url": "ExampleUrl"
}
```
### getFullName
Method: GET  
Path: api/user/getFullName  
Role: VIEWER  
Query Parameters: None  
Use: Used to get a users full name and surname as registered in their google account.  
__Response__  
```
{
    "fullName": "firstname lastname"
}
```
### getEmail
Method: GET  
Path: api/user/getEmail  
Role: VIEWER  
Query Parameters: None  
Use: used to get a users email address as registered in their google account.  
__Response__
```
{
    "email": "ExampleEmail"
}
```
   

## Event related Endpoints
 - These endpoints relate to the events

### createEvent
Method: POST  
Path: api/event/createEvent  
Role: MANAGER  
Use: Used to create an event.  
__Request__  
status == "success" | "failure"
```
{   
    "StartDate": "2023-06-10T12:34:56.789Z",
    "EndDate": "2023-06-13T12:34:56.789Z",
    "Name": "Latest of all Test events",
    "Category": "Project Demonstration",
    "Location": "Univercity street",
    "PublicEvent": true
}
```
__Response__
```
{
    "status": "success"
}
```

### deleteEvent 
Method: POST  
Path: api/event/deleteEvent  
Role: MANAGER  
Use: Used by a manager to delete an event.    
__Request__  
Note: status == "success" | "failure"  
```
{
    "eventId": "ExampleEventId"
}
```
__Response__
```
{
    "status": "success"
}
```

### getAllEventCategories 
Method: GET  
Path: api/event/getAllEventCategories  
Role: VIEWER  
Use: Used by a viewer to access all the different event categories in the system.
__Response__
```
{
    "categories": 
        [
            "Category1",
            "Category2",
            ...
        ]
}
```

### getAllEvents
Method: GET  
Path: api/event/getAllEvents  
Role: VIEWER  
Query Parameters: None
Use: Returns all events, publically accessible- and not publically accessible events.  
__Response__  
```
{
     "events": [
        {
            "FloorLayoutImgs": [],
            "_id": "ExampleId",
            "StartDate": "2023-06-12T02:34:00.000Z",
            "EndDate": "2023-06-14T04:34:00.000Z",
            "Name": "3UP Project day",
            "Category": "Project Demonstrations",
            "thisFloorLayout": null,
            "Stalls": null,
            "Sensors": null,
            "BTIDtoDeviceBuffer": null,
            "TEMPBuffer": null,
            "Manager": "ExampleId",
            "Requesters": [
                "ExampleId",
                "ExampleId",
                "ExampleId",
                "ExampleId"
            ],
            "Viewers": [
                "ExampleId"
            ],
            "createdAt": "2023-06-11T12:14:30.935Z",
            "updatedAt": "2023-07-13T11:02:38.782Z",
            "__v": 0,
            "FloorLayout": "{\"attrs\":{},\"className\":\"Layer\",\"children\":[]}"
        },...
     ]
}
```

### getEvent
Method: GET  
Path: api/event/getEvent?eventId=ExampleEventId  
Role: MANAGER  
Query Parameters: eventId: the desired event's id
Use: Returns the given event's details.  
__Response__
```
{
     "event":
        {
            "FloorLayoutImgs": [],
            "_id": "ExampleId",
            "StartDate": "2023-06-12T02:34:00.000Z",
            "EndDate": "2023-06-14T04:34:00.000Z",
            "Name": "3UP Project day",
            "Category": "Project Demonstrations",
            "thisFloorLayout": null,
            "Stalls": null,
            "Sensors": null,
            "BTIDtoDeviceBuffer": null,
            "TEMPBuffer": null,
            "Manager": "ExampleId",
            "Requesters": [
                "ExampleId",
                "ExampleId",
                "ExampleId",
                "ExampleId"
            ],
            "Viewers": [
                "ExampleId"
            ],
            "createdAt": "2023-06-11T12:14:30.935Z",
            "updatedAt": "2023-07-13T11:02:38.782Z",
            "__v": 0,
            "FloorLayout": "{\"attrs\":{},\"className\":\"Layer\",\"children\":[]}"
        },...
    
}
```

### getManagedEvents
Method: GET  
Path: api/event/getManagedEvents  
Role: MANAGER  
Use: Used to return all events managed by the given manager.   
__Response__
```
{
     "events": [
        {
            "FloorLayoutImgs": [],
            "_id": "ExampleId",
            "StartDate": "2023-06-12T02:34:00.000Z",
            "EndDate": "2023-06-14T04:34:00.000Z",
            "Name": "3UP Project day",
            "Category": "Project Demonstrations",
            "thisFloorLayout": null,
            "Stalls": null,
            "Sensors": null,
            "BTIDtoDeviceBuffer": null,
            "TEMPBuffer": null,
            "Manager": "ExampleId",
            "Requesters": [
                "ExampleId",
                "ExampleId",
                "ExampleId",
                "ExampleId"
            ],
            "Viewers": [
                "ExampleId"
            ],
            "createdAt": "2023-06-11T12:14:30.935Z",
            "updatedAt": "2023-07-13T11:02:38.782Z",
            "__v": 0,
            "FloorLayout": "{\"attrs\":{},\"className\":\"Layer\",\"children\":[]}"
        },...
     ]
}
```

### getAllActiveEvents
Method: GET  
Path: api/event/getAllActiveEvents  
Role: VIEWER  
Query Parameters: None
Use: Returns all active/ongoing events, publically accessible- and not publically accessible events.  
__Response__
```
{
     "events": [
        {
            "FloorLayoutImgs": [],
            "_id": "ExampleId",
            "StartDate": "2023-06-12T02:34:00.000Z",
            "EndDate": "2023-06-14T04:34:00.000Z",
            "Name": "3UP Project day",
            "Category": "Project Demonstrations",
            "thisFloorLayout": null,
            "Stalls": null,
            "Sensors": null,
            "BTIDtoDeviceBuffer": null,
            "TEMPBuffer": null,
            "Manager": "ExampleId",
            "Requesters": [
                "ExampleId",
                "ExampleId",
                "ExampleId",
                "ExampleId"
            ],
            "Viewers": [
                "ExampleId"
            ],
            "createdAt": "2023-06-11T12:14:30.935Z",
            "updatedAt": "2023-07-13T11:02:38.782Z",
            "__v": 0,
            "FloorLayout": "{\"attrs\":{},\"className\":\"Layer\",\"children\":[]}"
        },...
     ]
}
```

### sendViewRequest
Method: POST  
Path: api/event/sendViewRequest  
Role: VIEWER  
Use: Used by a viewer to request access to a not publically accessible event.  
__Request__  
Note: status == "success" | "failure"
```
{   
	"eventId": "ExampleId"
}
```
__Response__
```
{
    "status": "success"
}
```

### declineViewRequest 
Method: POST  
Path: api/event/declineViewRequest   
Role: MANAGER  
Use: Used by a manager to deny a viewer's request to view an event they manage.  
__Request__  
Note: status == "success" | "failure"
```
{   
	"userEmail": "ExampleEmail",
	"eventId": "ExampleEventId"
}
```
__Response__
```
{
    "status": "success"
}
```

### acceptViewRequest  
Method: POST  
Path: api/event/acceptViewRequest    
Role: MANAGER  
Use: Used by a manager to accept a viewer's request to view an event they manage.  
__Request__  
Note: status == "success" | "failure"
```
{   
	"userEmail": "ExampleEmail",
	"eventId": "ExampleEventId"
}
```
__Response__
```
{
    "status": "success"
}
```

### getAllViewRequests  
Method: GET  
Path: api/event/getAllViewRequests?eventId=ExampleEventId    
Role: MANAGER  
Query Parameters: eventId  
Use: Used by a manager to get all view requests made to their event.  
__Response__
```
{
     "users": [
        {
            "_id": "ExampleCurrentEventId",
            "Requesters": [
                {
                    "_id": "ExampleUserId",
                    "Role": "admin",
                    "FirstName": "ExampleFirstName",
                    "LastName": "ExampleLastName",
                    "Email": "ExampleEmail",
                    "createdAt": "2023-06-12T19:10:00.386Z",
                    "updatedAt": "2023-09-25T16:48:25.094Z",
                    "__v": 0,
                    "Viewing": [
                        "ExampleEventId"
                    ]
                },]
        }]
}
```

### getAllViewingEvents  
Method: GET  
Path: api/event/getAllViewingEvents    
Role: VIEWER  
Use: Used to get all event's details viewed by the Viewer.   
__Response__
```
{   
	 "events": [
        {
            "FloorLayoutImgs": [],
            "_id": "ExampleId",
            "StartDate": "2023-06-12T02:34:00.000Z",
            "EndDate": "2023-06-14T04:34:00.000Z",
            "Name": "3UP Project day",
            "Category": "Project Demonstrations",
            "thisFloorLayout": null,
            "Stalls": null,
            "Sensors": null,
            "BTIDtoDeviceBuffer": null,
            "TEMPBuffer": null,
            "Manager": "ExampleId",
            "Requesters": [
                "ExampleId",
                "ExampleId",
                "ExampleId",
                "ExampleId"
            ],
            "Viewers": [
                "ExampleId"
            ],
            "createdAt": "2023-06-11T12:14:30.935Z",
            "updatedAt": "2023-07-13T11:02:38.782Z",
            "__v": 0,
            "FloorLayout": "{\"attrs\":{},\"className\":\"Layer\",\"children\":[]}"
        },...
     ]
}
```

### removeViewerFromEvent  
Method: POST  
Path: api/event/removeViewerFromEvent    
Role: MANAGER  
Use: Used by a manager to revoke a viewers privilege to view an event.  
__Request__  
Note: status == "success" | "failure"
```
{   
	"userEmail": "ExampleEmail",
	"eventId": "ExampleEventId"
}
```
__Response__
```
{
    "status": "success"
}
```

### updateEventDetails  
Method: POST  
Path: api/event/updateEventDetails    
Role: MANAGER  
Use: Used by a manager to revoke a viewers privilege to view an event.  
__Request__  
Note: status == "success" | "failure" , 
StartDate, EndDate, Category, Location, PublicEvent are optional parameters and if they are present they will be updated if they are not they will not be updated.
```
{   
	"eventId": "ExampleId",
    "eventDetails":{
        "StartDate": "2023-06-11T12:34:56.789Z",
        "EndDate": "2023-06-14T12:34:56.789Z",
        "Category": "Project Demonstrations",
        "Location": "pretoria street 13",
        "PublicEvent": true
    }
}
```
__Response__
```
{
    "status": "success"
}
```

### updateEventFloorlayout 
Method: POST  
Path: api/event/updateEventFloorlayout   
Role: MANAGER  
Use: Used by a manager to update a given event's FloorLaout.  
__Request__  
Note: status == "success" | "failure"
```
{   
	"eventId": "ExampleId",
    "floorlayout": "{'sensort':10, 'stalls':10}"
}
```
__Response__
```
{
    "status": "success"
}
```

### getEventFloorLayout 
Method: GET  
Path: api/event/getEventFloorLayout?eventId=ExampleEventId  
Role: VIEWER  
Query Parameters: eventId: The Id of the desired event.  
Use: Used by a viewer to get the floor layout of an event.  
__Response__
```
{
    "floorlayout": "JSON representation of floor layout"
}
```

### uploadFloorlayoutImage 
Method: POST  
Path: api/event/uploadFloorlayoutImage  
Role: MANAGER      
Use: User by a manager to upload an image(s) to serve as the event floor layout background onto which other event items (stalls, sensores, walls) can be place in the Floor layout Editor.  
__Request__  
Note: Prepend the encoded Base64 string with the apt prefix below   
```
    jpeg: 'data:image/jpeg;base64,',   
    png: 'data:image/png;base64,',   
    gif: 'data:image/gif;base64,',   
    svg: 'data:image/svg+xml;base64,',   
    svg: 'data:image/svg+xml;base64,',   
    vnd: 'data:image/vnd.adobe.photoshop;base64,',   
    webp: 'data:image/webp;base64,',   
    tiff: 'data:image/tiff;base64,',  
```

```
{
    {
        "eventId": "ExampleId",
        "imageScale": 4,
        "imageType": "jpeg",
        "imgBase64": "base64 representation of image",
        "imageObj": "temp",
    }
}
```
__Request__  
status == "success" | "failure"  
```
{
    "status": "success"
}
```

### updateEventFloorlayoutImage 
Method: POST  
Path: api/event/updateEventFloorlayoutImage  
Role: MANAGER      
Use: User by a manager to update an floorlayout image, details.  
__Request__  
Note: Prepend the encoded Base64 string with the apt prefix as shown above.  
imageScale, imageType, imgBase64, imageObj are optional parameters if they are present they will be updated if they are not they will not be updated.
```
{
    "eventId": "ExampleId",
    "imageId": "ExampleId",
    "imageScale": 4,
    "imageType": "jpeg",
    "imgBase64": "base64 representation of image",
    "imageObj": "temp",
}
```
__Response__
status == "success" | "failure"  
```
{
    "status": "success"
}
```

### removeFloorlayoutImage 
Method: POST  
Path: api/event/removeFloorlayoutImage  
Role: MANAGER  
Use: Used by a manager to delete a floorlayout image associated with an event.  
__Request__  
Note: status == "success" | "failure"
```
{
    "eventId": "ExampleId",
    "imageId": "ExampleId"
}
```
__Response__
```
{
    "status": "success"
}
```

### getFloorLayoutImage 
Method: GET  
Path: api/event/getFloorLayoutImage?eventId=ExampleEventId  
Role: VIEWER  
Query Parameters: eventId: the event Id of the desired event  
Use: Used by a viewer to get the previously uploaded (by a manager) floor layout image of an event. Note that the image is encoded in Base64  
__Response__ 
```
{
    {
    "images": [
        {
            "_id": "ExampleId",
            "imageBase64": "Base 64 string"
            "imageObj": "temp",
            "imageType": "jpeg",
            "imageScale": 4,
            "eventId": "ExampleId",
            "createdAt": "2023-09-09T10:48:07.306Z",
            "updatedAt": "2023-09-09T10:48:07.306Z",
            "__v": 0
        }
    ]
}
}
```

### getEventDevicePosition
Method: GET  
Path: api/event/getEventDevicePosition?eventId=ExampleEventId&startTime=ExampleStartTime&endTime=ExampleEndTime  
Role: MANAGER   
Query Parameters: eventId: the event id of the desired event, startTime and endTime of the time interval, as strings.  
Use: Used by a manager to set the device positions for a certain time interval.  
__Response__
```
{
    "positions": [
        {
            "id": 10,
            "x": -15,
            "y": 10;,
            timestamp: "2023-06-12T02:34:00.000+00:00"
        }
    ]
}
```

### getEventStatistics
Method: GET  
Path: api/event/getEventStatistics?eventId=ExampleEventId   
Role: MANAGER  
Query Parameters: eventId: the event id of the desired event.  
Use: Used by a manager to set the device positions for a certain time interval.  
__Response__  
```
{
    "total_attendance": 1000
    "average_attendance": 950,
    "peak_attendance": 300,
    "turnover_rate": 300,
    "average_attendance_time": 8, 
    "max_attendance_time" 10: 
    "attendance_over_time_data": [{
        "time": 200,
        "devices": 450
    }, ...
    ]
}
```

## Global related Endpoints 
- These endpoints are used for saving globally accessable data, i.e. data accessibel across events

### createGlobal
Method: POST  
Path: api/global/createGlobal  
Role: MANAGER  
Use: Used by a manager to set globally accessible data, i.e. data accessible across events.  
__Request__  
Note: status == "success" | "failure",  
AttributeName and AttributeValue can be any attribute name, if AttributeName is already present it will be overwritten.
```
{   
	"AttributeName": "AttributeValue"
}
```
__Response__
```
{
    "status": "success"
}
```

### getGlobal
Method: GET  
Path: api/global/getGlobal?AttributeName=true  
Role: MANAGER  
Query Parameters: AttributeName is the name of the global attribute to access  
Use: Used by a manager to get globally accessible data, i.e. data accessible across events.
__Response__
```
{
    "AttributeName": "AttributeValue"
}
```