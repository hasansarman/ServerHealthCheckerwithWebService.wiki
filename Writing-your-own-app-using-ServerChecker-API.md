After installing and testing your service via WADL or WSDL. You are ready to install our IOS & ANDROID Apps.

You ve the chance to write your own via our services..

in order for you to get the REST json response via jquery you need to write your own code like the sample below.


connection url consist of the following

```jquery
http://[serverip]:[port]/StatusWebServiceRest/[functionname]/[username]/[password]
```

don't forget to change xxx.xxx.xxx.xxx with your ip address.
```jquery
 var connectionurl="http://xxx.xxx.xxx.xxx:9898/StatusWebServiceRest/JsonStatusFULL/admin/{}0-9-0980-9oijgiyg@#@$%?callback=";
$.ajax({
            type: 'GET',
            url:connectionurl,
            dataType:'jsonp',
            jsonpCallback:'callback',
            
            success: function(json){
               
               
    
               
                console.log(json);
                 
            }
             ,error: function(){
         
                 alert("ERROR CONNECTING TO SERVER !!");
                },
            
        });

```

Because of the CORS , we are offering our customers to use REST, it is easier to implement REST with its default JSON response via jsonp callbacks as the sample describes.





Credits
=======

* Hasan SARMAN https://radonrad.com