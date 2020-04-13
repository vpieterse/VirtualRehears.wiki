# Programming language of choice

The software is developed using TODO. The following are the attributes required 
* Execution speed:

Very fast execution is extremely important. This is particularly true for the server side. For this reason languages such as Java, Javascript and Python are not particularly suitable for this project.

* Parallel processing:

The core aspect of this application is the ability to receive multiple audio and video streams asynchronously and merging them into one synchronised stream. This is not doable if parallel processing is not applied appropriately.

* Mobile

Musicians who participate in a rehearsal from a remote location have to use a client implementation installed on their own device, which is most likely to be mobile devices such as smart phones.

* Cross platform

There should be minimal requirements for client devices. We want to support the widest variety of devices and platforms. We want to write code once only and compile for whatever platform is needed. For this reason native Android and the like are not a feasible choices.