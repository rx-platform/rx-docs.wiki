### Why do we need yet another framework?
________



We need a framework that enables Upper Layer software easily to interface with time accuracy needed for control systems. 

 - RX Platform enables programmers to deploy C or industrial (FBD, Ladder...) program as a definition for upper layers classes dynamic behavior.
 - Also Platform is constructed and allowed to be extended by applications written in C, C++, or industrial programing languages (FBD, Ladder)…

Why, well I'l try to explain...

```
class MyFridgeControler : RX.world.FridgrApp.FridgeControler
{
}
```
1. All current Open Source Projects that are widely accepted are oriented to Cloud/Enterprise Solutions ([NodeJS](https://nodejs.org), [MongoDB](https://www.mongodb.org), [NGiNX](https://nginx.org) ...)

2. Proprietary Software Solutions for Real-Time Platform already exists from Global Market Players (large engineering and industrial companies), and I think it's time to write a piece of software to cope with that.

3.  Create even better one by integrating it with all widely used Software Frameworks and Languages, also providing support for all Hardware Platforms and Operating Systems.

4. Industrial Networking is being more and more cooperative so with a support of couple of Standardized Protocols one can easily connect to virtually any Industrial Control System. This minimizes expenses of creating and certificating (it might be needed in Industrial Environment) Protocol Software.

5. Industrial Languages are also Standardized and there is no need for customization regarding Industrial Type Languages.

A framework that enables Upper Layer software easily to interface with. Also a framework that enables time accuracy needed for control systems. 
 - RX Platform enables programmers to deploy C or industrial (FBD, Ladder...) program as a definition for upper layers classes dynamic behavior.
 - Also Platform is constructed and allowed to be extended by applications written in C, C++, or industrial programing languages (FBD, Ladder)…
________

  -  [[Find out more about the platform itself|RX-Platform]]

  -  [[Learn about the code|The-Code]]
