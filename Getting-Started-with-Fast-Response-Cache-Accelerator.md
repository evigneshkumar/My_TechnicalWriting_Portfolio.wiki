# Getting Started with Fast Response Cache Accelerator

Fast Response Cache Accelerator(FRCA) improves the performance of your HTTP server by caching required files. It caches your text and images in TCP/IP when the server is accessed for the first time. FRCA serves you swiftly, the next time the server is accessed.

> Note:  
>  FRCA caches only pages that are not protected.  Dynamic pages and protected pages are not cached by FRCA. 


## How FRCA works
Lets consider you access a website ABC for the first time.
userID directive for the website is set to **`%%CLIENT%%`**, an environment variable.
Once FRCA is enabled, website is eligible for caching.

User JSMITH(userID) requests for homepage to the website ABC. JSMITH is prompted to enter username and password. JSMITH receives the homepage of ABC after entering the credentials. FRCA caches and places a copy of the website. 
  User (JSMITH -> Website (ABC) 

When another user JDOE(userID) requests for homepage to the site ABC, user is not promoted for credentials as the site is served from  FRCA's cache. 

> Tip: <br />
>For the user to prompt for authentication each time when accessed, add the website to FRCANoCaching Directive.  <br />
> Websites specified in FRCANoCaching directive are not cached by FRCA. 

## Enabling FRCA

To start caching files, you need to enable FRCA. FRCA, by default is disabled. 
You can enable FRCA by two ways:

#### Using Configuration File
Below are the steps to enable FRCA using configuration file,  httpd.conf
1. Open the Configuration file, **_httpd.conf_**
2. Set **_EnableFRCA_** Directive to **_"on"_**
3. Specify the **_FRCAXXX_** directives in configuration file

#### Using Configuration and Administration Forms
1. Click the Configuration and Administration Forms in the homepage of your HTTP server
2. Turn on Dynamic Caching by selecting Fast Response Cache Accelerator -> Enable Fast Response Cache Accelerator
In the homepage of your HTTP server, Turn on Dynamic Caching by:
_**Configuration and Administration Forms -> Fast Response Cache Accelerator -> Enable Fast Response Cache Accelerator**_


