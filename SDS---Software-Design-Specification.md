# SDS - Software Design Specification

## Introduction Document Goals

This document will show in detail the software architecture and design for the Project 'Bishvil' - community system. This document will provide several views of the system's design in order to understand the architecture.
Diagrams attached to this document for providing explanation of our plugin design.

## Main Product Features & Capabilities

|      | **Capability**  | **Capability Description** | **Risk Level** |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1| Add new requests| All types of users (contributor, service provider, administrator) can open requests from the four main types decided in the initial development | Critical |
|2| register and login system | Registration system in a database (currently firebase) in order for all user details to be registered in a protected location. | Critical |
|3| Chat  | Service girls will be able to correspond to each other in a room that we set up to give solutions to each other | Critical |
|4| Information Station | An area on the main page where management notices will appear  | Critical |



## UML Diagrams

### Deployment Diagrams

<img src="https://github.com/flashxyz/RemindYou/blob/master/UML%20Diagrams/Deployment%20Diagram%20UML.png?raw=true" alt="Deployment diagram" width="900" height="220">

### Class Diagram 

<img src="https://github.com/flashxyz/RemindYou/blob/master/UML%20Diagrams/MainUML%20Diagram.png?raw=true" alt="Class diagram" width="900" height="400">

## Persistence

#### Website:

The website based on wordpress, therefore it is based on wordpress database. All pages, content and any kind of data in website will be stored in Azrieli College wordpress database.

#### Plugin:

The information about the activities, as well the system structure and objects - will be stored in a database placed at the organization’s server(Azrieli College).Therefore, further maintenance and management will be in their hands.   

## Non-functional Requirements

* All system’s components are based on wordpress, as required.

* Wordpress CMS provides simple management interface which does not require any knowledge in software development or programming languages.

* The plugin is also based on wordpress. It is installed by using wordpress plugin installation manager.

* Wordpress supports mobile compatibility as default, therefore it will be also responsive.


## Initial Test Plan

#### Plugin Test Plan:

* installation test.
* Trivial functionality testing:
 * Add a new room
 * Create schedule system with constraints.
 * make a reservation.
 * delete/edit rooms.
 * remove reservation.

#### Website Test Plan:

* check website's compatibility with the plugin.


## SDS Review Summary