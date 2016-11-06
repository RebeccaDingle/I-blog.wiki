Welcome to the I-blog wikiWith the expansion in the web use and the quantity of web applications, different security dangers have additionally duplicated. The quantity of assaults on different online applications has expanded quickly amid the previous decade. 

Subsequently, web application designers must remain mindful of the best practices to secure their applications. Give me a chance to clarify some efforts to establish safety which helps in securing a .NET Application. Attempt these four approaches to keep up trustworthiness all through the advancement procedure. 

![](http://www.webmynesystems.com/images/dotnet-services.png)

**Disinfect the URL **

A designer has numerous procedures to empower security anticipation inside an application. Be that as it may, it is more imperative to keep the awful information from entering your site. The greater part of the security assaults happen when the question string values go through the URL. The best security practice is to characterize a typical place to whitelist the URL. 

Clean the URL with an arrangement of whitelisted characters and expel all the terrible ones. Hence, you would not support different characters separated from the whitelisted set. Keep in mind that boycotting is not a safeguard technique as a programmer can get through it effortlessly. 

**By what means Will You Encode a Data? **

While preparing and sending, we ought to dependably encode the information in the reaction got outside as far as possible. Keep in mind that the sort of encoding changes in view of the treatment of non-trusted information. Encoding the information makes the XSS scripts remain latent. It keeps it from being executed. Microsoft now gives the AntiXss library, which outfits a designer with advanced encoding techniques. 

**Securing the Services Calls **

It is essential to know whether you uncover the WCF benefits through fundamental HttpBinding. In any case, the informed transmitted will show up as a plain content. The interlopers will have the capacity to trap the demand and animate them effectively. You can utilize wsHttpBinding to transport the messages in a scrambled arrangement. This will counteract unapproved access to transmitted information. In spite of all, it is constantly better to host benefits under a SSL layer. 

**Killing the ViewStateMAC **

You will make a security escape clause in the .Net Application when you kill the ViewStateMAC. It happens on the off chance that you utilize ViewState on your pages. The interlopers will locate this simple to block. They will read the 64-bit encoded values and will adjust the qualities to misuse your site and bargain the security of any client. On the off chance that you turn it on, it guarantees that your ViewState qualities are encoded, yet a cryptographic encoding is likewise performed utilizing a mystery key.
