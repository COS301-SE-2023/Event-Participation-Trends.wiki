<div align="center">

![ept_logo](https://github.com/COS301-SE-2023/Event-Participation-Trends/assets/88578565/246ce6dd-d562-4a14-9b2d-f7b67e93de73)

# Event-Participation-Trends

</div>

***

Events and expos are fantastic opportunities to bring people together around a common cause or interest. In most cases it would be helpful for participants to see points-of-interest and plan out how they want to get most out of the time they have available with the amazing exhibitions.

With the always-online nature of modern devices, it has become more feasible to capture trends in participation and movement patterns of people in event spaces. This project aims to visualize the movement of groups of people within an event space to be used by managers of these events to plan for future events.

***

## The Tech Stack

#### Frontend

For our frontend, we have opted to use Angular in tandem with the TailwindCSS styling framework.

We chose Angular for its Typescript support, component based architecture that allows us to reuse recurring elements and its two way data bindings, allowing for efficient synchronisation between the UI and application state.

#### Backend

For our backend, we have opted to use NestJs.

We chose NestJs for its Typescript support, CQRS architecture, dependency injection and middleware software. This allows us to implement role-based authentication by adding guards to all of our endpoints.

#### Database

For our database, we chose MongoDB for its document-based storage, allowing for the efficient storage and retrieval of large amounts of simple data, which is a perfect fit for a large amount of device id's and positions begin saved every second in this poject.