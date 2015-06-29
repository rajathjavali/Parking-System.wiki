# Ringfort
Ringfort is a authorization system written in java. A library to authorize resources online. It has the functionalities of creating users, groups, adding/removing users to groups, creating resources for the subjects, and modifying their permissions. It helps us to verify if the subject has the required permissions to access and use various resources. It keeps track of the permissions which each and every subject has over a particular resource in order to give the subject the required actions which he is capable of over the resource.
###Background
Sharing of large and heterogeneous data pose challenges due to their sensitive nature. There is a need for a robust authorization mechanism to prevent unauthorized access to data. Only those with permission should be allowed access.
####Analogy
 - There is a need for an Authorization Middleware as a service.
 - Need to provide client abstraction.
 - Should use a simple, robust protocol for communication.
 - Need for a persistent data storage mechanism which will store all the entities
 - Inference should be made from this data when needed.

###What ringfort does?
- Unique identification of users and resources.
- Permission can be given for a particular mode of access.
- A user is allowed to access resources only in the mode having permissions for.
- Some Permissions are implied based on the user’s position in the hierarchy of subjects.
- User defined permissions are supported such as custom defined, domain specific and application specific.
- Provides flexibility of assigning subjects with roles. 
- Admin can run system diagnostics.
- Client Abstraction- By serialization and deserialization of data using JSON format.

###Services provided 
- Native interface - which uses the APIs directly
- Web interface - which is used to access methods through REST APIs
- Command line interface
- Administrative support 

###Tools and libraries used

#####Dropwizard - to provide web services
- Dropwizard has out-of-the-box support for sophisticated configuration, application metrics, logging, operational tools, and much more, allowing you and your team to ship a production-quality web service in the shortest time possible. 
- Dropwizard includes libraries such as Jetty, Jersey and Jackson, which provide awesome REST services, tuned HTTP server and JSON manipulators. 
- Dropwizard provides admin UI to monitor and run diagnostics

#####Google Guice - for dependency injection
- Guice has a very clean implementation of constructor Injection.
- Guice provides higher control over instantiation of objects.
- Guice is lightweight provides injection only.

#####OrientDB - for persistent data storage
- OrientDB is built for speed.
- OrientDB provides unmatched flexibility in data storage.
- Open source hence zero infrastructure costs.

###Data Representation
![Data Representation Logo](http://s2.postimg.org/qzluoclgp/Screen_Shot_2015_06_29_at_7_21_07_pm.png)

  - **Entities**
 - **Subject**
>- Group
>- User

 - **Resource**

  - **Relationships**
- **BelongsTo** - used to denote that an user belongs to the group.
Permission
- **CanRead** - used to denote that an user has read permission.
- **CanWrite** - used to denote that an user has write permission.
- **User defined permissions** - Combination of the above

### Installation

```sh
$ mvn clean install
$ java -jar ./ringfort-web/target/ringfort-web-1.0-SNAPSHOT.jar server 
```

###Native APIs
####create - this is of two types
#####create (user) - helps in creating new user which takes in User ID, App ID, and the Tenant ID. 
    API : User create (User user)
    Invocation : <RingfortClient> Object.create (user)
#####create (group) - helps in creating a new group which takes in a Group ID, App ID, and a Tenant ID.
    API : Group create (Group group)
    Invocation : <RingfortClient> Object.create (group)
 
####delete - this can help to delete the existing subjects. This is of two types
#####delete (user) - deletes an existing user
    API : boolean delete (User user)
    Invocation : <RingfortClient> Object.delete (user)
#####delete (group) - removes all the members from group and then deletes the group 
    API : boolean delete (Group group)
    Invocation : <RingfortClient> Object.delete (group)
    
####addMember* - helps in adding users as members to the group. Takes in a user object and a group object to which the user has to be added.
    API : Group addMember (User user, Group group)
    Invocation : <RingFortClient> Object.addMember (user, group)

####removeMember - this api helps in removing the user from the group if he is a member of the group.
    API : Group addMember (User user, Group group)
    Invocation : <RingfortClient> Object.addMember (user, group)

####changeMode* - this helps in assigning various permissions for a list of subjects based on rules which is stated in a policy. If the resource doesn’t exist then it creates a new resource and then allots the permissions.
    API : Resource changeMode (Policy policy)
    Invocation : <RingfortClient> Object.changeMode (policy) 

    *constraints - subject/s should be already existing.
####delete - To delete existing resource
           API : boolean delete(Resource resource)
           Invocation: <RingfortClient> Object.delete(resource)


###RESTFUL APIs


