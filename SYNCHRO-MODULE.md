
# API 
```
UrlRequest(url,response_type=None,on_response=None,on_error=None,
           redirect=None, method=None,  header=None, mode=None,
           cache=None,credentials=None,redirect_response=None,
           referrer_policy=None,integrity=None,destination=None,
           body=None,keepalive=False,debug=False)
```

 * url: complete url string
 * response_type: format response by default it's text. you can choice : text or json or blob
  example: for text format. In the callback function of the on_success 
  ```
  def succes(ev):
      print(ev)
  ```
  for json format. The format will be python dictionnary type
  ```
  def succes(ev):
      a = (type(ev))
      a --> <class 'dict'>
      #you can use like python dict ex : ev['variable']
 ```

for blob format. the format will be blob object
    ```
    def succes(ev):
        print(ev.type)
        print(ev.size)
    ```
* on_response: callback(result)
  Callback function to call when the result has been fetched.
*on_error: callback(error)
 Callback function to call if an error occurs.
* redirect: "url" domain page from website which send request. 
             The redirect parameter can be used to redirect to another URL to receive
             response succes. 
             all other paramater not compatibility
             redirect function only accepts text/string format 
           
            #login.html
            example : from synchro import UrlRequest 
            def error(err):
                if err:
                    alert(err)
                     
            UrlRequest(url ="http://127.0.0.1:8000/test/default/lse",
                       redirect="profil.html")
                
            #profil.html
            from synchro import request 
            def succes():
                if request:
                    print(request)
        

* method : str, defaults to GET. 
           Other method DELETE, HEAD, OPTIONS, POST, or PUT
           GET and HEAD not compatible with body parameter

* header : This is a Header Interface. dict, defaults to None
  ```
          hder =  { 'Content-Type': 'text/plain',
                     'Accept-Charset' : 'utf-8', 
                    'Accept-Encoding':'gzip,deflate'}
          UrlRequest(url=url, header=hder)
  ```
*  mode : str, "navigate", "same-origin", "no-cors", "cors",  default to "cors"

* cache: str,  "default", "no-store", "reload", "no-cache", "force-cache", "only-if-cached"
                default to "no-cache"
*credentials: str, "omit", "same-origin", "include" default to None 

* redirect_response :str,  "follow", "error", "manual" , default to "follow"

* referrer_policy :dtr,  "no-referrer","no-referrer-when-downgrade","same-origin","origin","strict-origin","origin-when-cross-origin","strict-origin-when-cross-origin","unsafe-url" default to None

* integrity: str,  is a security feature example : sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC default to None

* destination: str, option:  "", "audio", "audioworklet", "document", "embed", "font", "image", "manifest", "object", "paintworklet", "report", "script", "sharedworker", "style",  "track", "video", "worker", "xslt    
                    default to None
*body: dict,  body not compatible with   "GET", "HEAD" method parameter
    ```
    task = {"userId": "1","title": "PYFORM","completed": "False"}
    ```
* keepalive: Bool, default to False    
* debug: boolean, default to False     
 If True, it will use the to print information in console browser   


##EXAMPLE REQUEST 

```


<script type="text/python">
from browser import alert, window as win
from synchro import UrlRequest



def mado(ev):
    print(ev)

def erroring(err):
    if err:
        alert(err)


task = {"color": "red"}

ert = {'Accept': 'application/json',
      'Content-Type': 'application/json'}

UrlRequest("http://127.0.0.1:8000/test/default/lse",
            response_type="json",
            method="POST",
            header=ert,
            on_error=erroring,
            on_response=mado, 
            body=task)

</script>
```

## GET METHOD

```
def mado(ev):
    print(ev)

def erroring(err):
    if err:
      print(err)

UrlRequest("http://127.0.0.1:8000/test/default/lse",
            response_type="text", #json or blob 
            on_error=erroring,
            on_response=mado) #default GET

```
       