This project implements the OWIN middleware for custom external authorization systems. The idea behind custom authorization is very simple. Imagine your application is using authentication providers like Facebook, Twitter, Azure Active Directory etc. All these providers will provide you an OAuth token with a set of claims, which 
obviously have some ScmAuthorizeAttributemeaning in context of a token provider. However, none of them provide claims which are relevant to your organization. Some of providers like Azure Active Directory can be tweaked for that purpose, but most of them cannot. For example, imagine you have an REST-API operation called GetData() and you want that only specific users can call that operation. Most of samples which you can find in internet are mostly focused to authentication. It means once user is authenticated it can access all operations (methods/actions). This is an implicit authorization. In more complex applications especially in distributed systems and microservices, this is not very practicable approach.

To make this working you would typically do something like this:

    [Authorize(‘UsersWhoCanCallThisOperation’)  
    public void GetData(dynamic app) 
    {
          . . . 
    } 

By decorating the operation with attribute, you want to indicate, that only users who are in role of  ‘UsersWhoCanCallThisOperation’ may call this operation. This is very easy 
and architecturally nice way (aspect oriented) to request authorization by the framework. But the problem is that Facebook and most other OAuth providers do not provide you any way to attach any kind of roles/claims to your token. One of providers which was able to do that is Azure Access Control Service. 

Situation becomes even more complicate, when you decide to use multiple authentication providers in your application, which is increasingly popular scenario. In other words, your application 
has to use Facebook, Twitter and some custom authentication provider. Now you have to decide which of these token providers will be required to provide claims/roles for authorization? 
The answer is probably “No one”, because modern application use outsourcing authentication strategy. By peeking one token provider for this purpose you would tightly couple your application 
to your provider. In that case you become dependent on this provider. But this is not the only reason why to do that. In a world of massive integration, distributed systems and especially microservices, 
it is very important to have a system which provides very easy and transparent authorization rules across all of your services.

The right solution for this requirement would be to completely decouple authorization system of token provider. We at daenet have been using this strategy for almost one decade now. The system which we used 
is called Daenet Security Manager, which is successfully integrated in many customer projects. This open source solution enables you to define many applications, users, groups and roles. 
It consists of a Silverlight UI and WCF Web Service (guess: we started with this almost 10 years ago). 

Basically, we use Security Manager to organize applications and microservices and apply users to them. In context of an application we can specifies 
which users belongs to which groups. Finally every group contains a set of roles. And of course all this support parent, child relation ship including 
implicit role and group propagation form parent to child.

If I have such system, I would like to integrate it in my application (service) as easy as possible. This article shows how to that.

To understand how authorization is decoupled from your application and from authentication take a look on following example. Image you your application is using Azure Active Directory as token provider. If so, somewhere in the code 
of your Action (operation in WebApi) or MVC controller, you can insert following line of code:

     actionContext.RequestContext.Principal.Identity

In a case of AAD (Azure Active Directory) identity will be of type ClaimsIdentity, which means that there is a property ‘Claims’ on identity instance. 
Following picture shows (obfuscated) how claims look like. By default, you can decorate your operations (actions) with claims of Role-type. But as you se no any such claim is in there. 
Assume you want to inject in the list of claims your claim with name ‘UsersWhoCanCallThisOperation’’' and decorate your operation GetData as already shown above. All you have to do 
is to decorate your operation with ScmAuthorizeAttribute. This will do the magic.

    [ScmAuthorizeAttribute(‘UsersWhoCanCallThisOperation’)] 
    public ExpandoObject GetTool(string num, int? ver) 
    { 
       … 
    } 

This ScmAuthorizeAttribute-"attribute" is implemented in this GIT project.

Before operation is executed the code behind that attribute will be executed. This code first checks if the token is authenticated by authentication of your choice (in this example AAD). If so, 
roles for that identity will be looked up by some external system. First question here is, how the system does know how to lookup the right user. 
For this purpose in the configuration (see later in this article) you can set the attribute ‘nameClaim’, which basically defines which of claims (see picture below) will be use for lookup operation. 
Typically we use name claim ‘http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name’, but you can use any. So when nameClaim = ‘user1’, the authorization system will search for ‘user1’ and get his roles. 
ScmAuthorizeAttribute provides extensible external lookup. That means you can inject any kind of provide to lookup roles. NuGetPackage, which we ship provides a MockRoleProvider which is delivered in your solution with source code (see later). 

Additionally we provide a Security Manager Role provider, which is by default used if you don’t want to inject your one. In other words, if you don’t want to use SecurityManager for any reason, you can still use our NuGet package and inject your own provider. Security Manage Role Provider is implemented as internal class in SecManAuthorizationModule and communicates with Security Manager SOAP Web Service to lookup user’s roles. 
Following picture shows roles as delivered in AAD OAuth token. This is the list of claims before ScmAuthorizeAttribute has executed: 

    Results View	Expanding the Results View will enumerate the IEnumerable	
    [0]	{aud: 405818f4-8711-4228-869e-5a17ee658d90}	System.Security.Claims.Claim
    [1]	{iss: https://sts.windows.net/bb5ae0d6-336c-4ff7-874b-e015b166cc87/}	System.Security.Claims.Claim
    [2]	{iat: 1432796481}	System.Security.Claims.Claim
    [3]	{nbf: 1432796481}	System.Security.Claims.Claim
    [4]	{exp: 1432800381}	System.Security.Claims.Claim
    [5]	{ver: 1.0}	System.Security.Claims.Claim
    [6]	{http://schemas.microsoft.com/identity/claims/tenantid: b***}	System.Security.Claims.Claim
    [7]	{http://schemas.microsoft.com/identity/claims/objectidentifier: 5***c}	System.Security.Claims.Claim
    [8]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn: user1@**.onmicrosoft.com}	System.Security.Claims.Claim
    [9]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier: ***B28}System.Security.Claims.Claim
    [10]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname: User1}	System.Security.Claims.Claim
    [11]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname: User1}	System.Security.Claims.Claim
    [12]	{name: user1}	System.Security.Claims.Claim
    [13]	{http://schemas.microsoft.com/claims/authnmethodsreferences: pwd}	System.Security.Claims.Claim
    [14]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name: user1@**.onmicrosoft.com}	System.Security.Claims.Claim
    [15]	{nonce: 8fc36072-4e66-46c4-8e17-9d58b02ed5fa}	System.Security.Claims.Claim
    [16]	{pwd_exp: 2341914}	System.Security.Claims.Claim
    [17]	{pwd_url: https://portal.microsoftonline.com/ChangePassword.aspx}	System.Security.Claims.Claim

All claims shown above originate from the OAuth token as issued by provider. After the authorization has executed you will notice additional roles in the identity:

Results View	Expanding the Results View will enumerate the IEnumerable	
    [0]	{aud: 405818f4-8711-4228-869e-5a17ee658d90}	System.Security.Claims.Claim
    [1]	{iss: https://sts.windows.net/bb5ae0d6-336c-4ff7-874b-e015b166cc87/}	System.Security.Claims.Claim
    [2]	{iat: 1432796481}	System.Security.Claims.Claim
    [3]	{nbf: 1432796481}	System.Security.Claims.Claim
    [4]	{exp: 1432800381}	System.Security.Claims.Claim
    [5]	{ver: 1.0}	System.Security.Claims.Claim
    [6]	{http://schemas.microsoft.com/identity/claims/tenantid: b***}	System.Security.Claims.Claim
    [7]	{http://schemas.microsoft.com/identity/claims/objectidentifier: 5***c}	System.Security.Claims.Claim
    [8]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn: user1@**.onmicrosoft.com}	System.Security.Claims.Claim
    [9]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier: ***B28}System.Security.Claims.Claim
    [10]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname: User1}	System.Security.Claims.Claim
    [11]	{http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname: User1}	System.Security.Claims.Claim
    [12] {name: user1}	System.Security.Claims.Claim
    [13]	{http://schemas.microsoft.com/claims/authnmethodsreferences: pwd}	System.Security.Claims.Claim
    [14] {http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name: user1@**.onmicrosoft.com}	System.Security.Claims.Claim
    [15]	{nonce: 8fc36072-4e66-46c4-8e17-9d58b02ed5fa}	System.Security.Claims.Claim
    [16]	{pwd_exp: 2341914}	System.Security.Claims.Claim
    [17]	{pwd_url: https://portal.microsoftonline.com/ChangePassword.aspx}	System.Security.Claims.Claim
    [18]	{http://schemas.microsoft.com/ws/2008/06/identity/claims/role: MyApp.Schleifer}	System.Security.Claims.Claim**
    [19]	{http://schemas.microsoft.com/ws/2008/06/identity/claims/role: MyApp.Dreher}	System.Security.Claims.Claim**
    [20]	{http://schemas.microsoft.com/ws/2008/06/identity/claims/role: MyApp.Toolmanagement}	System.Security.Claims.Claim**
    [21]	{http://schemas.microsoft.com/ws/2008/06/identity/claims/role: MyApp.Admin}	System.Security.Claims.Claim**

As you see, the system has merged original claims with the list of custom claims (of role type). Now you can decorate your operations with any of roles 18-21.

By using of such kind of authorization we provide you a system called SecurityManager to organize applications, users, groups and roles. But by using of this OWIN middleware you can easily inject your own role provider. One of them is provided in a NuGet package (see bellow). Imagine how easy is to extend Facebook or twitter OAuth tokens of you external users with custom roles which are 100% under your control. This is a nice opportunity to integrate your own authorization with cloud based token providers. Let them do authentication and you take a care about authorization.

This project is available as NuGet package 'DaenetSecurityManagerOwin' at : https://www.nuget.org/packages/DaenetSecurityManagerOwin/1.0.10https://www.nuget.org/packages/DaenetSecurityManagerOwin/1.0.10
 or
Install-Package DaenetSecurityManagerOwin 


