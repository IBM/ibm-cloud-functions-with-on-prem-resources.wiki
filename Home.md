# Short title

Create serverless functions that interacts with on-premise resources

# Long title

Create a Secure Gateway tunnel to make serverless functions communicate with on-premise resources

# Author

* Anthony Amanse <anthony.amanse@ibm.com>

# URLs

### Github repo

* https://github.com/IBM/ibm-cloud-functions-with-on-prem-resources

# Summary

This code pattern demonstrates the use of serverless computing and on-premise resources. On-premise resources such as databases and web applications can be securely accessed by serverless functions with the use of a Secure Gateway tunnel. The serverless functions can then be triggered through events and/or REST APIs.

# Technologies

* Serverless
* Node.js
* Databases
* Object Storage

# Description

The application demonstrates [IBM Cloud Functions](https://www.ibm.com/cloud/functions) (based on Apache OpenWhisk) that interacts with on-premise resources by using [Secure Gateway](https://www.ibm.com/cloud/secure-gateway). The use case demonstrates how you can allow IBM Cloud Functions access to your on-premise resources such as databases and web applications. This code pattern uses a local CouchDB deployment that will be accessed by the serverless functions. This code pattern will also use a local Minio, an open source object storage server, and will be served through a local Node.js web application. The local resources will be exposed through a Secure Gateway tunnel.

The serverless functions for CouchDB will utilize the existing [OpenWhisk's Cloudant package](https://cloud.ibm.com/docs/openwhisk/cloudant_actions.html#cloudant_actions). This is possible since Cloudant is based on CouchDB and has almost similar [APIs](https://cloud.ibm.com/docs/services/Cloudant/api/compare.html#comparison-of-ibm-cloudant-and-couchdb-api-endpoints). An action will be triggered by changes in the database. In this case, the action will output the document ID. Other actions such as creating and reading a document can be invoked through the `wsk` command. Another scenario is executing actions via REST APIs. The actions will interact with the local Node.js web application that's using an object storage. The actions will create a bucket and an object from a URL. All the actions will utilize the Secure Gateway tunnel.

When the reader has completed this Code Pattern, they will understand how to:

* Allow Cloud Functions to access on-premise resources
* Create a Secure Gateway tunnel that will be used by serverless functions

![architecture diagram](https://github.com/AnthonyAmanse/ibm-cloud-functions-with-on-prem-resources/blob/dev/docs/architecture.png?raw=true)

## Flow

1. The user inserts a document on the on-premise database
2. A trigger is fired once the document was inserted in the database
3. An action connected to the trigger is invoked. The action simply prints the document ID of the inserted document
4. The user can also interact with the on-prem database via the actions available in the cloudant package
5. The user can also interact with serverless functions via REST APIs by using API Gateway that is easily integrated with IBM Cloud Functions.
6. The actions are doing http requests to the available cloud host that is exposed by the Secure Gateway service.
7. All the interaction with the on-prem database goes through a tunnel via the Secure Gateway service that is also installed in the on-prem environment.

# Instructions

1. Clone the repo
2. Create Secure Gateway service with IBM Cloud
3. Run CouchDB and Minio with Docker
4. Deploy IBM Cloud Functions
5. Test with database events
6. Test with REST API to access on-prem webapp

# Components and services

> List all components and services that play a prominent role in your pattern. Components are IBM products, any open source project, or solutions that are NOT IBM Cloud Services. Services are services available in the IBM Cloud (public) Catalog.

> To view all components see [http://developer.ibm.com/components](http://developer.ibm.com/components).

> To view services, see [https://console.bluemix.net/catalog/](https://console.bluemix.net/catalog/)

* IBM Cloud
* Docker
* IBM Cloud Functions
* IBM Secure Gateway

# Runtimes

* Node.js

# Related IBM Developer content

> List any IBM Developer resources that are closely related to this pattern, such as other patterns, blog posts, tutorials, etc..

* [Run serverless functions with stock market data at rest](https://developer.ibm.com/patterns/run-serverless-functions-with-stock-market-data-at-rest/)
* [Create a hybrid cloud with API Connect and Secure Gateway](https://developer.ibm.com/patterns/create-hybrid-cloud-api-connect-secure-gateway/)

# Related links

> Provide any non-IBM Developer resources that you need to link to that are NOT components or services

* [CouchDB](http://couchdb.apache.org/): A NoSQL database
* [Minio](https://minio.io/): An open source object storage server compatible with S3 APIs

# Announcement
> Every pattern must have an announcement post that introduces it. The announcement should explain why the pattern is important or useful. The announcement is an invitation to try the pattern; you can expand on why you created the pattern, discuss any challenges that you overcame, or expand on the technologies that you're using.

> *Announcements should be at least 2-3 paragraphs*

> The Secure Gateway Service provides a quick, easy, and secure solution to connect anything to anything. The solution provides a persistent connection between on-premises or third party cloud environments and the IBM Cloud.


Hybrid cloud is when you both utilize private and public cloud. For instance, you may be using on-premise database and storage for your sensitive data. At the same time, you may be using public cloud platform for the other parts of your architecture like web applications or static files. One challenge can be trying to tap into on-premise resources from the public cloud. Serverless is one public cloud resource that's available for developers to use and in order for serverless functions to interact with on-premise resources, you would need a tunnel that connects them. The Secure Gateway service allows you to connect your serverless functions to your on-premise resources.

Even though public cloud is becoming more popular, some solutions would still want to use on-premises or private cloud platform to handle sensitive data or workloads. Using Secure Gateway service allows the connection between the two platforms, public and private. The code pattern uses local deployments of CouchDB and Minio as the on-premise resources and uses Docker to easily deploy them.