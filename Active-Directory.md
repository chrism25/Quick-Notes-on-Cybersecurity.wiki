* The Active Directory is the directory of Microsoft and the Identity Management Service for Windows. This directory is present on Windows Servers and mostly used as an Exchange Server, Sharepoint Server and for third party applications and services.
* Some of the different directory services are:
**  Active Directory Domain Services(AD DS): Core Active Directory service used to manage users and resources.
** Active Directory Lightweight Directory Services(AD LDS): Low-overhead version of AD DS for directory-enabled applications.	
** Active Directory Certificate Services(AD CS): Issues and manages digital security certificates.
** Active Directory Federation Services(AD FS): Shares identity and access management information across organizations and enterprises.
** Active Directory Rights Management Services(AD RMS): Manage information rights like controlling access permissions to documents, workbooks, presentations, etc.
* Some Fundamental AD features and capabilities are:
** Schema: Defines the classes of objects and attributes contained in the directory.
**  Global Catalog: Contains detailed information about every object in the directory.
**  Query and Index Mechanism: Allows users, administrators, and applications to efficiently find directory information.
**  Replication Service: Disseminates directory data across the network.
* The Active Directory schema supports various types of objects like User, Group, Contact, Computer, Shared Folder, Printer, and Organizational Unit, along with a set of descriptive attributes for each object. For example, User Object attributes include information like the user’s name, address, and telephone number.
* Active Directory makes use of other security and networking protocols including LDAP (Lightweight Directory Access Protocol), DNS (Domain Name System), and Microsoft’s version of the Kerberos authentication protocol.
* When a server runs AD DS is called a domain controller, AD DS is used to authenticate users and control access to network resources. Normally Windows domain networks have the primary domain controller and one or more backup domain controllers for resiliency. Administrative defined policies granted access to particular resources whenever a domain authenticates a user at login.
* The Active Directory stores information about network users (names, phone numbers, passwords, etc.) and resources (servers, storage volumes, printers, etc.) in a hierarchical structure consisting of domains, trees, and forests.
* A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database, and it is identified by a DNS name like company.com.
* A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
* A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration, but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.
* In order to simplify administration and policy management, objects within a domain should be grouped into organizational units (OUS). These units mirror functional, geographical, or business structures and apply group policies to simplify administration. Additionally, OUS make it easier to delegate control over resources to various administrators. 
* Among some of the benefits that AD provides, the following are key:
** Improvement of security by controlling access to network resources
** Provides extensibility so companies can easily organize Active Directory data to align with their organizational structure and business needs.
** Simplify the management and reduce operations expenses by centrally managing user identities and access privileges across the enterprise.
** Support of redundant components and data replication to enable high availability and business continuity
* Azure Active Directory is Microsoft’s next-generation, cloud-based identity management solution used to control access to SaaS solutions like Microsoft 365 (Office 365), internally developed cloud apps running on Azure, as well as traditional enterprise applications and other on-premises resources. It adds support for just-in-time access controls, multi-factor authentication and passwordless technologies, native mobile-device management, and identity federation standards like SAML and Oauth2, among other capabilities.
*CyberArk Identity integrates with both Active Directory and Azure AD and enables you to provide Single Sign-On, Multi-Factor Authentication, and Lifecycle Management capabilities for users stored in these directories.
***
* This is a large piece of information that should be complemented with some practical work in order to absorb it better. This is definitely useful in my way to comprehend the Network field.

**Cited Source:**

https://www.cyberark.com/what-is/active-directory
