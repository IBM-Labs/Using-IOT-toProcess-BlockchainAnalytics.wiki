Welcome to the Using-IOT-toProcess-BlockchainAnalytics wiki!
## Short Name
IoT receiving blocks from Blockchain and run Analytics

## Short Description
Build an IoT project with Watson IoT Platform and Node-RED to organize users and do analytics on blocks coming from Blockchain

## Offering Type
* Emerging Technologies

## Introduction
This IoT app will insert incoming values from Blockchain into the Cloudant database, then it will be retrieved to go through analysis for the Node-Red dashboard and through sending it in events to the Watson IoT Platform for streaming graphs, device counting and other showcases.

## Authors
* [Hovig Ohannessian](https://github.com/hovig)

## Code

* [https://github.com/IBM/Using-IOT-toProcess-BlockchainAnalytics](https://github.com/IBM/Using-IOT-toProcess-BlockchainAnalytics)
- Please let us know what you think about this project. Comment on it, [open issues](https://github.com/IBM/Using-IOT-toProcess-BlockchainAnalytics/issues) and/or give us suggestions or reach us out.

## Demo
* Live demo - [https://think-iot-processor.mybluemix.net/ui/#/0](https://think-iot-processor.mybluemix.net/ui/#/0)

## Video
* Watch video - [https://youtu.be/qI3a5QU0iys](https://youtu.be/qI3a5QU0iys)

## Overview
For better viewing and understanding with the transactions happening within Blockchain, without having to access the hyperledger network, this IoT app example targets this requirement for the first time. [Our application setup in this tutorial will do that](https://github.com/IBM/Using-IOT-toProcess-BlockchainAnalytics). 

The IoT app plays the role of organizing the users, list them for different use purposes and receives values from the transactions for analytical displays and track transactions processed into a graph.

IoT is taking into consideration the new users, then registers them as devices. It takes the generated values, in this example it can be the steps and fitcoins, to do an overall counts of these values and transactions.

This can be taken into different use cases to whether use it per single user and run its analytics or an overall analytics as we did in this project.


## Flow
![](https://raw.githubusercontent.com/hovig/Using-IOT-toProcess-BlockchainAnalytics/master/docs/iot-blockchain.png) 

## Architecture
**_IMPORTANT_: For more detailed step-by-step instructions, please make sure you visit the README.md page on the [Github repo](https://github.com/IBM/Using-IOT-toProcess-BlockchainAnalytics/blob/master/README.md).**

Choose from IBM Cloud/Bluemix Catalog the Internet of Things service, name it and create it. After few minutes when your app is ready, open Cloudant and create a database with the name of `secretmap`.

Click your app's URL to open your Node-Red editor. Copy in there all the contents from the json file inside the scripts folder and paste them in the import box.

Blockchain Network will pass the blocks where all the information will be taken and be saved to be used for analytics and display the values on the Node-Red dashboard as seen in the above image.

1- Make sure to have Cloudant database service available and binded to your Bluemix/IBM Cloud app instance.

2- Make sure also to have a Watson IoT Platform created and binded as a service too.

3- Dashboard needs to be created in the Node-Red if it's not taken care of by the code import.

> Make sure you can see the Internet of Things Platform and Cloudant services available in your Bluemix: `Dashboard -> Connections`.


## Included components

* [IBM Bluemix](https://bluemix.net)
* [Internet of Things Platform](https://internetofthings.ibmcloud.com/#/)
* [Cloudant DB](https://www.ibm.com/analytics/us/en/technology/cloud-data-services/cloudant/)
* [IBM Cloud Functions](https://console.bluemix.net/docs/openwhisk/index.html#getting-started-with-cloud-functions)
* [Node-RED](https://console.bluemix.net/docs/openwhisk/index.html#getting-started-with-cloud-functions)

## Technology
* [Blockchain](https://developer.ibm.com/code/technologies/blockchain/)
* [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)

## Blog post
Want to combine IoT with Blcockchain? IBM gives you that experience to design an interactive app that will work as a plug-in to the an already set up Blockchain Hyperledger Network. This app will receive the incoming blocks from the blockchain and set device IDs on Watson IoT Platform, also store its data for each user and perform the data analysis. [Check the Tutorial](https://github.com/IBM/Using-IOT-toProcess-BlockchainAnalytics). 

The IoT app plays the role of organizing the users, list them for different use purposes and receives values from the transactions for analytical displays on a dashboard on the platform itself with other multiple great panels to get more information about each device, device total count, value display and real-time graph.

Besides what Node-RED is doing from storing information on Cloudant database and communicating with IoT Platform, it is also providing an UI where the blockchain transactions, fitcoins, steps and other analytic displays are listed on there based on our pattern.

Happy IoT-Blockchain coding. Let us know what you think, comment, contribute or open issues for more interactions.  






## Related links

* [IBM Bluemix](https://bluemix.net/)  
* [IBM Bluemix Documentation](https://www.ng.bluemix.net/docs/)  
* [IBM Bluemix Developers Community](http://developer.ibm.com/bluemix)  
* [IBM Watson Internet of Things](http://www.ibm.com/internet-of-things/)  
* [IBM Watson IoT Platform](http://www.ibm.com/internet-of-things/iot-solutions/watson-iot-platform/)   
* [IBM Watson IoT Platform Developers Community](https://developer.ibm.com/iotplatform/)
* [Node Red](https://nodered.org/)


