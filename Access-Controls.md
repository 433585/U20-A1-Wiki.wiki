# Access controls

Access controls refer to the security features that define any users able to access and make significant changes to the resources of the operating system of a device. One of the main objectives of having access controls is to prevent unauthorized individuals from gathering or modifying sensitive data within a system. It ensures that only individuals who are authorized to view or alter the data can access it.


### Mandatory Access Control (MAC)

One way to restrict access to resources is through mandatory access control, which has a predefined set of security rules which define the sensitivity of the information contained in the resource and the user's permission to access it. These security rules are often defined by the policy administrator of the system or data and restrict the individual ability of a resource owner to grant or deny access to a file object.


### Role-Based Access Control (RBAC)

Rather than a system containing a general policy to decide user permissions, RBAC is a type of access control that grants user permissions based on their decided roles within organizations. It is typically utilized within large commercial and government organizations due to its ability to facilitate security with a large population of users without complications.
![image](https://github.com/433585/U20-A1-Wiki/assets/112941899/ce623941-1dea-4f70-8f7e-d0805f74ad5a)

_[Source: Role-Based Access Control](https://en.wikipedia.org/wiki/File:Role-based_access_control.jpg)_



### Discretionary Access Control (DAC)

Unlike Mandatory Access Control, Discretionary Access Control provides users an amount of control over their data. Data owners are able to define permissions for other users and groups. This means that users have the power to determine who has access to their resources and what can be done with them rather than pre-constructed rules.

## Justification (M1) / Analysis (D1)


For administrating and supporting an IT system, Mandatory Access Control (MAC) makes sense for a number of reasons. In certain scenarios, laying out specific rules and restrictions are necessary in upholding an IT system, administrators can use it to create rules and policies that specify permissions for access based on roles and clearance levels. This can help prevent potential threats due to unauthorized access. In situations where data integrity and confidentiality are critical, this level of detail is essential.

_Although MAC holds it's advantages, there are also some components that can be seen as tedious. For example, administrators must adjust the access controls to reflect changes made to the deletion or archiving of old data. This will prevent unauthorized access to data that is no longer relevant._

Role-Based Access Control (RBAC) is an access control model that can be used successfully in managing and supporting an IT system for several reasons.
RBAC lowers the possibility of human mistake in access management due to the permissions for each role being pre-determined rather than assigning permissions per user. It improves overall security by reducing the possibility of granting extra privileges to the incorrect users as well as providing easier control within a large organization of important data.

_In IT systems where access requirements are subject to frequent changes, RBAC may not provide the necessary flexibility. If a user's role doesn't exactly match their updated duties, users may find it restricting. Regular reviews and updates are necessary to ensure roles accurately reflect current organizational needs._

Discretionary Access Control (DAC) offers an alternative control model that provides the owner the ability to restrict resources and allow users certain privileges at their discretion. DAC allows the user a more customizable approach to access management wherein users are able to tailor access rights according to particular requirements, giving other people or groups varying degrees of access wherever necessary, meaning this method is very flexible. The owner is also able to transfer object ownership to other users.

_Although DAC's flexibility and user-oriented approach can prove very useful, security issues may arise, especially within users that do not manage their access permissions responsibly. If users allow access irresponsibly, it could result in the unintentional breach of sensitive data. It is important to be educated on how to correctly utilise this method before attempting to implement it within an IT system._
