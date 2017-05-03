**Project Inception / Planning Page**

This document serves us as a documentation, and a guideline to the implementation of our product, and supply a snapshot of the intended system from multiple points of view.    
In this project, our team are planing to build a mini social-network web application for the lone girls.
The application help to the girls in many issues (communication, night culture, accessories donation).


### Steps
- First planing with the organization.
- Project Design (features, structure, etc.)
- Division of labor between team members.
- Start Working and testing each step.

### General list of product features:
* Login & Register system.
* Add/Edit/Delete topics.  
* Special design (Working with a designer) 
* Admin control system.
* User Profile    

### Development  Framework
[Angular2](https://angular.io/)<br/>
[AngularFire](https://github.com/angular/angularfire2)<br/>
[FireBase](https://firebase.google.com/)

### Risk Management

| * | Risk's Type | Risk | Probability | Severity | Weight (s * p) | Risk prevention |
|---| ----- | -------- | ----------- | --------------- |--------- |   --------- |    
|1 | Development  |  We do not know the development and work environment. The language is new to us.   |    0.3     | 4 | 1.2 | We will learn the language on the Internet, watch videos and consult with experts in order to get ready for the project and get to know the development environment.|
|2 | Development  |  The application doesn't handle with the load.   |    0.7      | 2| 1.4 | We will understand from the client before starting work the number of potential users and the number of entries he thinks the application will have.|
|3 | Estimation | We did not correctly estimate the development time and time needed for each iteration.   |    0.4     | 4 | 1.6 | We will learn the language on the Internet, watch videos and consult with experts in order to get ready for the project and get to know the development environment.|
|4 | Technology|  Lower application performance -Problems and mismatch as a result of the updated versions of operating systems.   |    0.2     | 3 | 0.6 | Pushing updates to the application and improvement of the code.|
|5 | Requirement |  Customer requirements do not match the app.   |    0.6     | 4 | 2.4 |We'll sit with the client for a long time on the demands for deep understanding. We will present him with an archetype after two weeks of work.|
|6 | Resources  |  Financial resources are insufficient.   |    0.2     | 5 | 1 | In-depth analysis of requirements and the reduction of costly transparency requirements such as graphic artist or designer.|
|7 | Requirement|  The customer change requirements.   |    0.7     | 4 | 2.8 |Showing a prototype to the client for reduction and prevention surprises.|
|8 | Technology |  A complicated user interface to use.   |    0.2     | 4 | 0.8 |We will discuss the interface on the interface and try to match it to the client's needs.|
|9 | Development |  We do not know the development and work environment. The language is new to us.   |    0.6     | 5 | 3 | We will sit with the customer and explain that changing the requirements may lead to the application falling and that the requirements will be final and planned to the ground.|
|10 | Development  |  Lack of knowledge in software that we fail to develop the functions  |    0.1     | 4 | 0.4 |We will learn the language well. We will watch many videos that teach it. We will read a lot of materials and consult with experts such as the academic staff of the course.|

**Basic Architecture**
## **1. Use-Case**
<img src="https://github.com/Nir-Cohen/Bishvil/blob/master/usecase.png">
## **2.state diagram**



<mxfile userAgent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.96 Safari/537.36" version="6.5.7" editor="www.draw.io" type="github"><diagram name="Page-1">3Vpdc5s4FP01PCYDEh/2Y+Nm053ZdjKTnd3towwyMMWICrl29tevZAkjJNLajhzi9YvRRV+cczn3SsKDi/XugaKm+EwyXHnAz3Ye/OgBEPgh4H/C8iwtEfSlIadlpir1hqfyX9y1VNZNmeF2UJERUrGyGRpTUtc4ZQMbopRsh9VWpBqO2qAcW4anFFW29e8yY4W0ziK/t3/CZV50Iwe+urNE6beckk2txvMAXO1/8vYadX2p+m2BMrLVTPDegwtKCJNX690CVwLbDjbZ7rcX7h7mTXHNjmmgePqBqo169E+kZdzyVKAlYmqS7LkDZluUDD81KBXlLSffg3cFW1e8FPDLVVlVC1IRuq8NswjPspDbW0bJN6zdmYEljGN+R42PKcO7F58hOCDDPQ6TNWb0mVdRDUBHi3K2IFTlbU9d0AFeaLTFyoaUt+SHrnvE+IUCbRzAcATANeaWR+FiJnyc7kZc4h2fwl1GNsv9HQHdaciuZilO0zFkl7Mo5IDAO1SVec1tKYcRUzdQQwPqt0Q6spD+neF1exUuGsIJXTS2gLMww3X2QcimcJcKtW2ZDkHDu5L9w6/920iVvorSARycWXpqQMOHIxuaYk12bLQ0NKIRMDobxRVi5Y/hiGMIqREeSVmznowoMMiIDJDlTFUrXTyNjmBidOTDYUcM0Rwzq6M9YYfHPorDuUsOw0Qj8ca/FfPmhprPRlZIoq78VWv8iGnJpyy05BXUq9dYQqNp6FTekLjyhjACg46sd9edN3RT1txhUZwera0IMYk2zieUxiCwgPyyHwH4f5QrO35fBaAxmBJROyE6Xak6JeLa1EvTXoq08vly9G60JzADSHim9gCD8vnlpMdOw87nl9MJDHqD/xO/ceiI33j+Zvza2eIDX8/ydTfwLxFjcMBFMRmTxHmcQOQq/46GoRnYiji/lCAmNqC4xhRVV41oEPu/hHR2KUhnFqQfssw7d9PifQAKkgkBtZcXElCxwr5OOMNoOji7oSw47/+6//LndeIZHyGhyaXwtLN0C8S33sGQcXKyxMIgoyPn1LwiMBa/wL9YYtFx9hoSj6VqKloO8Jkvycm8zM/jhaOHnrVqjajQnj7hnmbZ49mku9i36velwmC4MfWT1aC22wWA/sbf+jF0uqHVZSP6qgNMKg5DTuG5G1qB4RzwcuIA7Yj5Gj8Z3b50qv5zm/NoSs6jK+TcRVTXtCE8eifB+WmGb3tDMGkgukZ3sPMDmTTXeOuJ7wTIprH845Wp82q1AuOnqFm8jCNXS2UDw66suUI84gouMmcIR96xuBKHzw3FfcX4+0Z8cXDHtjeS0RsmjqgPdl4zK+mgasWofj/O1f++87ZBNW9ToTofNMK13eZBMisb8geSbYf9cfN+vkPru3kEoRm7shWZ1kmPcZ3ePKE7uzxc8G9haO4+HxEyEjcxo5O7QcyYdk35C6k/eq/a6Ce5XMhweRbx0qm3y0Shk+P3Q7oRmyJHpIdmwnE26bzYfw0nq/efHML7/wA=</diagram></mxfile>

### Process
In this project, our team are planing to build a mini social-network web application for the lone girls.
The application help to the girls in many issues (communication, night culture, accessories donation).


### Initial Planning
Upload after the meeting with Bishvil organization.

### Remarks
- We are planing to work in [Agile software development](https://en.wikipedia.org/wiki/Agile_software_development)
- The project is planned to built in TypeScript with Angular2 program - web application.
- The product is explosive with a free cloud service, we choosed to work with FireBase @ google.
- We plan to share our project in GitHub and work synchronized with that tool.
- The code will be written in a predefined format which was agreed by team members.



