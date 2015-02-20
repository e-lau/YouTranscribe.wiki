# Links
* [Deployed Vertical Prototype](http://ec2-52-10-67-85.us-west-2.compute.amazonaws.com/staging)
* [GitHub Repository](https://github.com/e-lau/YouTranscribe)

# Technical Overview

**Coding Language used (front-end/back-end) to build application, and why.**   
* Front end: HTML, CSS, JavaScript - Apply what we learned in class.
* Back end: Node.js Server for Stripe stuff - Node.js is simple and Stripe is generally used for payments.


**Cloud Platform used to deploy application, and why.**
* Amazon Web Services - It's what we use in our labs and we understand it.

**API structure, and why.**
* Stripe API - To handle payments.
* YouTube API - Our application is based on YouTube videos.
* Parse API - To store user information and video transcriptions and requests.

**Cloud Database used to store application data, and why.**
* Parse - To store user information and video transcriptions and requests.

**Code repository used, and why.**
* Github - It allows free collaboration among group members.

**Other Cloud Services used, and why.**
* Google Identity Provider - YouTube is owned by Google, so it would make sense for our users to have a Google account since they would be transcribing or requesting transcriptions for YouTube videos.
* dploy.io - Allows quick and easy deployments and can be easily connected to GitHub.

##UML
Use Case Diagram:
![Use Case Diagram](https://github.com/e-lau/YouTranscribe/blob/master/uml/uml/UseCaseDiagram.png)

Class Diagram:
![Class Diagram](https://github.com/e-lau/YouTranscribe/blob/master/uml/uml/ClassDiagram.png)