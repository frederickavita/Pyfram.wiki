# LIST API

* number(value, message_error=None, message_valid=None) #check if field number
* Boolean(value, message_error=None, message_valid=None) #check if  boolean
* email(value, message_error=None, message_valid=None) #check if email
* url_valid(value, message_error=None, message_valid=None)
* lenght(value, min, max, message_error=None, message_valid=None)

## EXAMPLE 

```


<script type="text/python">
from browser import alert, document as doc
from validator import email  




def valid(ev):
    rt = email(doc['input1'].value, 
          message_error="wrong email format",
          message_valid="format it's ok")
    if rt[0]:
        alert("{a} for value {b}".format(a=rt[1], b=rt[2]))
    else:
        alert(rt[1])

doc['button'].bind("click", valid)








</script>


</body>



<input id="input1"   placeholder="write" type="email">

<button id='button' >validation</button>




```
