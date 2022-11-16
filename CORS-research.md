# CORS research

## Motivation
This document contains research about web security, specifically about CORS. I choose to do my research about CORS because when I'm making a website I often see a CORS error and I do not know what to do about it.

## Research questions

### Main question
* How to configure CORS in a ASP.net project

### Sub questions
* What is CORS
* What requests use CORS
* What is the functional operation of CORS
* What are insecurity's derived from CORS

## What is CORS
CORS is a HTTP-header based mechanism that allows the server to specify what origins expect itself are allowed to request resources from the server. CORS is dependent from the 'preflight' mechanism where the browser makes a request before sending the actual request to check if the server allows that origin to make requests. The preflight mechanism contains a headers that also are present in the actual request. 

An example of CORS is: the front-end JavaScript code that is on https://example-a.com uses the fetch API to make a request to https://example-b.com/data.json.

For security reasons the browser limits cross-origin HTTP request that are originating from scripts. For example the XMLHttpRequest and the Fetch API follow the same-origin policy. This means that an application that uses these API's only can make requests to the origin that has loaded the application except when the request has the correct HTTP-headers.

Source(s): https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS, https://en.wikipedia.org/wiki/Cross-origin_resource_sharing

## What requests use CORS
* Calling the XMLHttpRequest or the Fetch-API's
* Web fonts (for cross-domain font use in @font-face in CSS)
* WebGL Textures
* Images/videoframes drawn on a canvas with drawImage()
* CSS-shapes and images

Source(s): https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

## What is the functional operation of CORS
The cross-origin resource sharing standard works by adding a new HTTP-header that tells the server what origins are permitted to request information from a web browser. For HTTP-request methods that can cause side-effect on the servers data it is required that the browser makes a preflight request. it requests supported methods from the server with the HTTP-options request header, upon approval from the server it sends the actual request.

CORS failures result in errors bot for security reasons specifics about the error are not available in JavaScript. The code only know that there is an error just not specifically what. The only way to determine what happened is to look in the console of the browser for details.

source(s): https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS, https://en.wikipedia.org/wiki/Cross-origin_resource_sharing

## What are insecurity's derived from CORS
A lot of modern browsers use CORS to allow access to sub-domains and third parties. Their implementation is often wrong or to flexible to ensure everything works just fine, this can lead to exploitable vulnerabilities.

### Origin reflection
When you want to get data from 'https://example-b.com' for 'https://example-a.com' then you have to configure this in the configuration of CORS on 'https://example-a.com' by adding the 'Acces-Control-Allow-Origin' as followed: 'Access-Control-Allow-Origin: https://example-b.com'.

But when you want to access to origin with an other domain it wont work because you can not give a list with static domains in this header. You can fix this by using a wildcard header or letting it generate dynamically. Generating the headers dynamically can lead to insecurities when not done correctly. A lot of server read the origin from the request and they dynamically add this origin to the request header, but this also happens when a bad domain try's to access the resource. You can easily check this by making a request with a custom domain and check if the server gives a response.

This is called 'Origin refection' because the server reflects the request domain in the 'Acces-Control-Allow-Origin' header.

A big problem with this method is that when the 'Access-Control-Allow-Credentials' is true a bad domain can send cookies to the server to request a private key and so the sensitive data gets leaked. This can be easily done with plain JavaScript.

### Wildcard Origin
A solution to fix the previous problem is to use a wildcard. With this wildcard you give access to all domain including bad domains. the wildcard gets specified as "Access-Control-Allow-Origin: *". This can cause problems when the data on the server needs to be a secret but this solution is less problematic than the previous one because with this the 'Access-Control-Allow-Credentials' header never gets send with the request. When the server does not have any authentication sensitive data can leak.

### Null Origin
Some domains allow a special origin called the 'Null Origin' which is set with 'Access-Control-Allow-Origin: null'. This is a problem because it allows to access everything on the server with credentials. You check if this happens when the request sends the 'Access-Control-Allow-Credentials' header.

How can this null header be generated? It is clear that when you send a request from a specific origin this origin will be set in the header. A couple of stack overflowers show that every local HTML files set the null origin. This is handy for attackers they can easily achieve the null origin with an iframe and so the private key can be retrieved. 

### Expanding origin
Sometimes you see that a header is set with a regex expression for example everything that ends on 'secure-bank.com' such as 'api.secure-bank.com' and other sub domains. But with with this option it could be that the domain 'not-so-secure-bank.com' makes a request and access the data from the server.

So always try to deviate from dynamically set headers and try to narrow down it as much as possible. And always test calling the server from different origins.

Source(s): https://portswigger.net/web-security/cors, https://medium.com/swlh/exploiting-cors-misconfiguration-vulnerabilities-2a16b5b979

## How to configure CORS in a ASP.net project
When making a request to an ASP.net web API from a JavaScript based framework you will get a CORS error. To fix this error we need to correctly configure the CORS policy in the ASP.net project. With the research done it is clear that we need to set the headers to as less origins as possible, when possible to only one. In the ASP.net code go to the program.cs file and add the following code.

![image](https://user-images.githubusercontent.com/43666923/202142033-da49a9f2-4c5d-417e-bb8f-1d55d6879f3b.png)

This solution will add the wildcard origin to the all request. This is one of the more secure ways of allowing all origins this is nice for when the application is in the developing stage. When the application gets to production add the following code.

![image](https://user-images.githubusercontent.com/43666923/202141697-6da44f6d-2e60-417b-80c3-1b526bbedbce.png)

This code will only allow request from 'http://localhost:4200' and only allow the get method. Configure this to your desire. When set you can test if the application is correctly configure by sending a request from the set origin and one from another origin and you will see the following. 

![image](https://user-images.githubusercontent.com/43666923/202143067-86e79a9e-f49d-47b9-82f3-7ed994844525.png)
![image](https://user-images.githubusercontent.com/43666923/202142948-cc94a7a3-f5f0-43a1-bd01-a9982c8e0b65.png)
 
It worked! We now have a correctly set CORS policy that is so secure as possible.

## Conclusion
This study sought to answer the question: 'How to configure CORS in a ASP.net project'. For this I researched what CORS actually is, how it exactly works, which request uses CORS and what the disadvantages are of methods to set up CORS. I have investigated this using the DOT framework.

So it turned out that CORS is an HTTP header that can be set for which origin(s) are allowed to access data from a server. Sometimes CORS use a pre-flight mechanism that checks in advance whether the request that the user/app wants to make is actually allowed based on the CORS settings. With CORS you can set which origins and HTTP method are allowed to be made to your backend server.

CORS is most used with Fetch-API's and XMLHttpRequest. It is also used for Web Fonts, WebGL textures, images and video frames created with the drawImage(), and CSS shapes and images.

So there are a couple of different option on how to configure CORS is your project. But almost all of those options have their own vulnerabilities. You can set that all origins may reach your server, but this is a bad idea for logical reasons. So the best way is to be as specific as possible when declaring CORS. If possible, set only configure one origin and make sure you only allow the methods that are actually used. If this is not possible, make sure you secure your backend as well as possible with another security such as authentication.