## General Information
# Project name:
- Bishvil - For more information, please visit our homepage in the README file
# Team Members: 
- You can go to our main wiki page and read more about the team members. [Team Member](https://github.com/Nir-Cohen/Bishvil/wiki/Team)
* [Nir Cohen](https://github.com/Nir-Cohen)
* [Eddie Lavian](https://github.com/EddieLavian)
* [Tal Yehousha](https://github.com/TalYehoshua)
* [Netanel Morli](https://github.com/netanelm54)
* [Roi Shani](https://github.com/roysha1)

## Change history:

|      | **Version**  | **Date** | **Information** |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1| 1.0 | 1.4.17 | Starting version |
|2| 1.1 | 2.5.17 | Prototype |
|3| 1.2  | 2.5.17 | .... |
|4| 1.3 | 2.5.17  | ... |

## Introduction
A web application that will help build the service in Israel. The purpose of the application is to connect and connect girls
Service from all over the country and create a collaborative environment in which the girls will be able to raise issues related to everyday life
Interaction between girls who speak different languages ​​and shared entertainment. The app is designed to be a chat forum
In which the girls will be able to get to know and interact with them on various subjects.
In addition, the application will link the service's employees with donors and hosts. Donors can donate money or equipment,
And the hosts will be able to host Shabbat meals or holiday eves. In addition we will make sure to connect the app to the various services offered by the company such as Facebook, Instagram and more.

## Scope
A system that will be built as web application will be built. The system will be typed in the languagescript language using the angular2 directory.
In the initial stage we will make sure to make a registration system through the Firebase system. We made sure to update the organization in advance that they would have to provide their database, towards the end of the work if we could make the change for them.
The applet will build in a packet so that there are four main topics:
* Shabbat service
* Items for delivery
* night life
* Current messages (Chat system)

The system will include 3 main users:
* Volunteer - A user with the right to create a message on the relevant subjects, including the option to edit and delete the message.
* Service Bat - A user with different privileges, who will only have some options to join and create their own.
* Contributor - partial permissions ie only the subjects relevant to it.

There are additional extensions that are not central: such as the current messages from the organization's coordinator will be displayed to anyone who enters the site.
There is a need on the part of the client that the application be reliable and have information security, that is, the information about the service girls
Will be confidential. On the other hand, there will be information relevant to both sides, both for building the service and for donors / hosts. In addition to each bat
Service / donor who wants to register requires approval from the client.

# Glossary of Terms
* "Forum" - an area where girls can discuss between them and raise issues related to their daily lives. There will be several forums
For example "evening entertainment".
* "Different users": When registering for each registrant there are different privileges, such as when registering as a service girl
You are granted permissions to the forum or the nightlife area, these privileges will not be given to contributors.

# Use Cases
* **Table of players and stakeholders and their goals**

|      | **Object name**  | **Targets**       
| ----- | ------------ | ------------------------------ | 
|1| Daughter of service | The connection between a service girl and another service daughter, and between a service girl and a donor / host. |
|2| Volunteer | Volunteer Full viewing and editing permissions | 
|3| Donates | The possibility of hosting on Shabbat and contributing to the organization of a mother's property or voluntary assistance | 
|4| Webmaster | Monitoring the registration of girls and donors, and maintaining the application. | 
|5| Product developers. | Product development for the customer | 

* **UML**

* **Usage scenarios**
**The main scenario that links all parts of the application is posting in the application forum**

|      | **Object name**  | **Targets**       
| ----- | ------------ | ------------------------------ | 
|1| leading actor | A service girl / volunteer |
|2| Purpose | A service girl wants to raise a topic or question for all the different girls. | 
|3| Scope and level | User Forum System. | 
|4| Stakeholders and interests | The various service girls may respond or become interested in anything related to them. | 
|5| Description. | A service girl will be allowed to post messages in the forum and become an active member of the chat | 
|6| Trigger. | A service girl will be allowed to post messages in the forum and become an active member of the chat | 
|7| Description. | A service girl will be allowed to post messages in the forum and become an active member of the chat | 
|8| Description. | Direct connection between the various service girls and the creation of a cooperative and social area for them | 
|9| Prerequisites. | Service girl will need to register and get approval because she is really part of the organization | 
|10| Successful termination conditions. | The service girl received a response to her question and / or found a company that identified with her. | 
|11| Termination failure conditions. | A service girl did not receive a response from the forum. | 
|12| A major success scenario. | ** The system displays a main screen with messages going through the forum. ** The service enters the forum that deals with its area of ​​interest. ** The service sends messages and watches messages from its members. ** The service finds a new company or responds to a problem it had. | 
|13| Extensions (Errors). | Creating different forums in the forum, saving the information that passes through each forum, and trying to bridge the gap Language gaps between service girls. | 
|14| Alternative scenarios | There will be chat, one area for messaging and messages between different service girls | 



