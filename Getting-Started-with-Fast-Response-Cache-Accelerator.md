# Getting Started with Fast Response Cache Accelerator

Fast Response Cache Accelerator (FRCA) improves the performance of your HTTP server by caching required files. It caches your text and images in TCP/IP when the server is accessed for the first time. FRCA serves you swiftly the next time the server is accessed.

> Note:  
>  FRCA caches only pages that are not secure.  Dynamic pages and protected pages are not cached by FRCA. 


## How FRCA works
Assume you are visiting website ABC for the first time. The userID directive for the website is set to **`%%CLIENT%%`**, an environment variable. Once FRCA is enabled, websites are eligible for caching. FRCA caches the website and responds quickly when requested for the website again. 

For example, User JSMITH (_userID_) requests the homepage of the website ABC. User is prompted to enter a username and password. After entering the credentials, user receives the homepage and FRCA caches a copy of the homepage.
<p align = center> <img src = https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/Jsmith.jpg></p>
<p align = center>Figure 1. User Response through HTTP server</p>
When another user JDOE (_userID_) requests the homepage of the site ABC, the user is not prompted for credentials as the site is served from FRCA's cache. The response is significantly fast, and wait time is reduced as a result of FRCA.

<p align = center> <img src = https://github.com/evigneshkumar/My_TechnicalWriting_Portfolio/blob/main/JDOE.jpg></p>
<p align = center>Figure 2. User Response through FRCA Caching</p>

> Tip: <br />
> For the user to prompt for authentication each time when accessed, add the website to FRCANoCaching Directive.  <br />
>  Websites specified in FRCANoCaching directive are not cached by FRCA. 

## Enabling FRCA

To start caching files, you need to enable FRCA. By default, FRCA is disabled. You can enable FRCA in two ways:

### Using Configuration File
Below are the steps to enable FRCA using configuration file,  httpd.conf
1. Open the Configuration file, **_httpd.conf_**
2. Set **_EnableFRCA_** Directive to **_"on"_**
3. Specify the **_FRCAXXX_** directives in configuration file

### Using Configuration and Administration Forms
1. Turn on Dynamic Caching on the homepage of your HTTP server by:  <br />
_**Configuration and Administration Forms -> Fast Response Cache Accelerator -> Enable Fast Response Cache Accelerator**_
2. Configure Fast Response Cache Accelerator using the appropriate options <br />
> Note: This is same as configuring directives in **_httpd.conf_** file. For information related to configuration options, visit [online help](google.com). 
3. Once configured, **restart HTTP Server** to apply the latest settings.
<!---  1. Click the Configuration and Administration Forms in the homepage of your HTTP server
 2. Turn on Dynamic Caching by selecting Fast Response Cache Accelerator -> Enable Fast Response Cache Accelerator -->

## Directives used in FRCA
The two directives mainly used in FRCA are:
|EnableFRCA|FRCANoCaching|
|---|---|
|Use this when you need to enable caching.<br/>If the EnableFRCA directive is set to off, the HTTP server does not cache files in FRCA. | Use this to specify URIs that are not to be cached. <br/> Any URIs that are not in this list are cached in FRCA| 
|For Example:<br/> _`EnableFRCA on`_ <br/> Default setting: _`EnableFRCA Off`_ <br/>  Initial configuration file setting: _`EnableFRCA Off`_ |For Example:<br/> _`FRCANoCaching /usergroup/*.html`_ <br/> _`FRCANoCaching /Docs/*.pdf`_ <br/> Initial configuration file setting: _`Not defined`_|


