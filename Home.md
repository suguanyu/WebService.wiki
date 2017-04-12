### SOAP & REST are webservices. Okay, what's a webservice?
In a nutshell, Webservice is a software that's platform independent. If you design it to give 'bar' by taking 'foo' it does it irrespective of who gives 'foo'.
If you create a webservice in Java Language and host it on a server, an application written in PHP/.NET/C# etc.. can use that application. As simple as that. 

Now, what's the use of a platform independent software? You must've definitely come across various websites(Quora for example) that have log-in & sharing options to facebook. Now, how practical is it for all those websites that integrate with facebook to use the same technology as that of facebook. It's just not possible. So facebook creates a webservice and exposes it to all these websites, which use it for authentication.

Now that you've got an idea as to what's a webservice, let's move on to REST & SOAP. They are simply two different flavours of webservices. SOAP is more of an old school technology and REST is more of a contemporary technology. Webservices that use REST framework are called RESTFUL webservices.I'll leave it there. You can get into more depth once you start making webservices.

### JSON & XML are basically two different formats to exchange data. I'll give an example here. Say Quora has to send credentials(username & password) to facebook for authentication. 

This is how it looks.

XML
<credentials>
      <username>yeswanthdevisetty</username>
      <password>12345</password>
</credentials>

JSON
{"credentials":[
    {"username":"yeswanthdevisetty", "password":"12345"}
]}

The data that's transfered is same in both the cases. It's just that the formats are different. So, JSON & XML are nothing but, different formats used for data exchange between webservices. I hope it helps.