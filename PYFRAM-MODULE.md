
## Hide & Show Function



```
hide(selector css) #hide elements 
show(selector css) #show elements

```
```
<script type="text/python">
from browser import document as doc
from pyfram import hide, show

def hide_element(ev):
    hide('#London')

def show_element(ev):
    show('#London')

doc['hide'].bind("click", hide_element)
doc['show'].bind("click", show_element)
</script>

</script>



<h2>Testing Hide Show function </h2>


<p>
        <button class="w3-button w3-blue" id="hide"  >Hide</button>
        <button class="w3-button w3-blue"  id="show" >Show</button>
        </p>


<div id="London" class="w3-panel w3-blue">
        <h2>London</h2>
        <p>London is the capital city of England.</p>
      </div>
      
      <div id="Paris" class="w3-panel w3-blue">
        <h2>Paris</h2>
        <p>Paris is the capital of France.</p> 
      </div>
      
      <div id="Tokyo" class="w3-panel w3-blue">
        <h2>Tokyo</h2>
        <p>Tokyo is the capital of Japan.</p>
      </div>
</body>
```

## Toggle Hide/Show ##

```
toggle_show(selector css)

```

```
<script type="text/python">
from browser import document as doc
from pyfram import toggle_class

def toggle(ev):
    toggle_class('#London', 'w3-red')

doc['toggle'].bind('click', toggle)

</script>

<p>
<button class="w3-btn w3-red" id="toggle">Toggle Class</button>
</p>

<div id="London" class="w3-panel w3-red city">
        <h2>London</h2>
        <p>London is the capital city of England.</p>
      </div>
      
      <div id="Paris" class="w3-panel w3-red city">
        <h2>Paris</h2>
        <p>Paris is the capital of France.</p> 
      </div>
      
      <div id="Tokyo" class="w3-panel w3-red city">
        <h2>Tokyo</h2>
        <p>Tokyo is the capital of Japan.</p>
      </div>


</body>



```

## Toggle between two classes

```
toggle_class(selector,'property','class','class')
```
```
<script type="text/python">
from browser import document as doc, window as win 
from pyfram import toggle_class 

def toggle(ev):
    toggle_class('#London','w3-red','w3-green')


doc['toggle'].bind("click", toggle)

</script>


```

## Add Style to HTML ##
```
add_style(selector,'property','value')
```
```
<script type="text/python">
from browser import document as doc
from pyfram import add_style 

def modif_style(ev):
    add_style('#London','background-color','cyan')

doc["style"].bind("click", modif_style)

</script>

        <h2>Testing  with CSS STYLE</h2>

        <p>Click the button to add a red background color to id="London".</p>
        
        <p>
        <button  id="style" >Add Style</button>
        </p>
        
        <div id="London" class="w3-panel w3-border city">
          <h2>London</h2>
          <p>London is the capital city of England.</p>
        </div>
        
        <div id="Paris" class="w3-panel w3-border city">
          <h2>Paris</h2>
          <p>Paris is the capital of France.</p> 
        </div>
        
        <div id="Tokyo" class="w3-panel w3-border city">
          <h2>Tokyo</h2>
          <p>Tokyo is the capital of Japan.</p>
        </div>
        


```

## Add and Remove Classes to HTML ##

```
add_class(selector,'class') #Add a class
remove_class(selector,'class') #remove a class

```
```

<script type="text/python" >
from browser import document as doc 
from pyfram import add_class, remove_class

def clas_ad(ev):
    add_class('#London','w3-red')

def clas_re(ev):
    remove_class('#London','w3-red')

doc['add'].bind("click", clas_ad)
doc['remove'].bind("click", clas_re)

</script>

```

## Add and Remove Multiple Classes ##

```
add_class(selector,'list class')
remove_class(selector,'list class')

```
```
<script type="text/python" >
from browser import document as doc
from pyfram import add_class, remove_class

def add_multiple_class(ev):
    add_class('#London','w3-red w3-xlarge')

def remove_multiple_class(ev):
    remove_class('#London','w3-red w3-xlarge')


doc['add'].bind("click", add_multiple_class)
doc["remove"].bind("click", remove_multiple_class)

</script>
```

## HTML Filters
```
filter_html(selector)
```
```

<script type="text/python" >
from browser import document as doc, window as win 
from pyfram import filter_html

def filt(ev):
    filter_html("#id01", 'li', 'inp')

doc['inp'].bind("input", filt)

</script>

<h2>Filter List</h2>

<p>Search for a name in the input field:</p>

<input id="inp" class="w3-input w3-light-gray" placeholder="Search for names..">

<ul id="id01" class="w3-ul w3-margin-top">
  <li>Alfreds Futterkiste</li>
  <li>Berglunds snabbköp</li>
  <li>Centro comercial Moctezuma</li>
  <li>Ernst Handel</li>
  <li>FISSA Fabrica Inter. Salchichas S.A.</li>
  <li>Galería del gastrónomo</li>
  <li>Island Trading</li>
  <li>Königlich Essen</li>
  <li>Laughing Bacchus Wine Cellars</li>
  <li>Magazzini Alimentari Riuniti</li>
  <li>North/South</li>
  <li>Paris spécialités</li>
</ul>

</body>


```
## HTML Filters TABLE 

```
filter_html(selector)
```

```
<script type="text/python">
from browser import document as doc 
from pyfram import filter_html

def filt(ev):
    filter_html("#id01", '.item', 'filter')
    

doc['filter'].bind("input", filt)


</script>


<body class="w3-container" onload="brython()" >
<p>
<input id="filter" class="w3-input" placeholder="Search for names..">
</p>

<table id="id01" class="w3-table-all">
    <tr>
    <th>Customer</th>
    <th>City</th>
    <th>Country</th>
    </tr>
    <tr class="item">
    <td>Alfreds Futterkiste</td>
    <td>Berlin</td>
    <td>Germany</td>
    </tr>
    <tr class="item">
    <td>Berglunds snabbköp</td>
    <td>Lule </td>
    <td>Sweden</td>
    </tr>
    <tr class="item">
    <td>Centro comercial Moctezuma</td>
    <td>México D.F.</td>
    <td>Mexico</td>
    </tr>
    <tr class="item">
    <td>Ernst Handel</td>
    <td>Graz</td>
    <td>Austria</td>
    </tr>
    <tr class="item">
    <td>FISSA Fabrica Inter. Salchichas S.A.</td>
    <td>Madrid</td>
    <td>Spain</td>
    </tr>
    <tr class="item">
    <td>Galería del gastrónomo</td>
    <td>Barcelona</td>
    <td>Spain</td>
    </tr>
    <tr class="item">
    <td>Island Trading</td>
    <td>Cowes</td>
    <td>UK</td>
    </tr>
    <tr class="item">
    <td>Königlich Essen</td>
    <td>Brandenburg</td>
    <td>Germany</td>
    </tr>
    <tr class="item">
    <td>Laughing Bacchus Wine Cellars</td>
    <td>Vancouver</td>
    <td>Canada</td>
    </tr>
    <tr class="item">
    <td>Magazzini Alimentari Riuniti</td>
    <td>Bergamo</td>
    <td>Italy</td>
    </tr>
    <tr class="item">
    <td>North/South</td>
    <td>London</td>
    <td>UK</td>
    </tr>
    <tr class="item">
    <td>Paris spécialités</td>
    <td>Paris</td>
    <td>France</td>
    </tr>
    <tr class="item">
    <td>Rattlesnake Canyon Grocery</td>
    <td>Albuquerque</td>
    <td>USA</td>
    </tr>
    <tr class="item">
    <td>Simons bistro</td>
    <td>København</td>
    <td>Denmark</td>
    </tr>
    <tr class="item">
    <td>The Big Cheese</td>
    <td>Portland</td>
    <td>USA</td>
    </tr>
    <tr class="item">
    <td>Vaffeljernet</td>
    <td>Århus</td>
    <td>Denmark</td>
    </tr>
    <tr class="item">
    <td>Wolski Zajazd</td>
    <td>Warszawa</td>
    <td>Poland</td>
    </tr>
</table>





</body>

</html>



```

## HTML Sort

```
sort_html(selector)
```

```
<script type="text/python">
from browser import document as doc , window as win 
from pyfram import sort_html

def sorting(ev):
    sort_html("#id01", "li")

doc['sorting'].bind('click', sorting)

</script>


<h2>Sort List</h2>

<p>Click the button to sort the list.</p>
<p><button id="sorting" class="w3-button w3-black">Sort</button></p>

<ul id="id01" class="w3-ul w3-black">
  <li>Oslo</li>
  <li>Stockholm</li>
  <li>Helsinki</li>
  <li>Berlin</li>
  <li>Rome</li>
  <li>Madrid</li>
</ul>



</body>

</html>

```

## Sort Tables

```
sort_html(selector)
```

```

<script type="text/python">
from browser import document as doc , window as win 
from pyfram import sort_html

def sorting1(ev):
    sort_html("#myTable", ".item", 'td:nth-child(1)')

def sorting2(ev):
    sort_html('#myTable', ".item", 'td:nth-child(2)')

doc['sorting2'].bind('click', sorting2)
doc['sorting1'].bind('click', sorting1)

</script>


<h2>Sort List</h2>

<p>Click the button to sort the list.</p>

<table id="myTable" class="w3-table-all">
    <tr>
      <th id="sorting1" style="cursor:pointer">Name</th>
      <th id="sorting2" style="cursor:pointer">Country</th>
    </tr>
    <tr class="item">
      <td>Berglunds snabbköp</td>
      <td>Sweden</td>
    </tr>
    <tr class="item">
      <td>North/South</td>
      <td>UK</td>
    </tr>
    <tr class="item">
      <td>Alfreds Futterkiste</td>
      <td>Germany</td>
    </tr>
    <tr class="item">
      <td>Königlich Essen</td>
      <td>Germany</td>
    </tr>
    <tr class="item">
      <td>Magazzini Alimentari Riuniti</td>
      <td>Italy</td>
    </tr>
    <tr class="item">
      <td>Paris spécialités</td>
      <td>France</td>
    </tr>
    <tr class="item">
      <td>Island Trading</td>
      <td>UK</td>
    </tr>
    <tr class="item">
      <td>Laughing Bacchus Winecellars</td>
      <td>Canada</td>
    </tr>
  </table>
  



</body>


```
## HTML SLIDES SHOWS 
```
slide_show(selector_css, interval)
```

```
<script type="text/python">
from browser import document as doc , window as win 
from pyfram import slide_show

slide_show('.nature', 1000)


</script>

<body onload="brython()">



    <p>Images with class="nature" will be in the slideshow:</p>
    
    <img class="nature" src="https://www.w3schools.com/w3js/img_snowtops.jpg" width="100%">
    <img class="nature" src="https://www.w3schools.com/w3js/img_mountains.jpg" width="100%">
    <img class="nature" src="https://www.w3schools.com/w3js/img_nature.jpg" width="100%">

    












</body>



```

## HTML INCLUDES 
```
include()

```
Save the HTML you want to include in an .html file : 
example :content.html

```
<a href="https://www.w3schools.com/html/">HTML</a><br>
<a href="https://www.w3schools.com/css/">CSS</a><br>
<a href="https://www.w3schools.com/bootstrap/">Bootstrap</a><br>
<a href="https://www.w3schools.com/js/">JavaScript</a><br>
<a href="https://www.w3schools.com/sql/">SQL</a><br>
<a href="https://www.w3schools.com/php/">PHP</a><br>
<a href="https://www.w3schools.com/w3css/">W3.CSS</a><br>

```
Including HTML is done by using a py-include-html attribute:
```
<div py-include-html="content.html"></div>
```

``` 
<script type="text/python">
from browser import document as doc 
from pyfram import include

include()


</script>


<div py-include-html="content.html"></div> 










</body>

```

## DISPLAY 1 
```
search_attrib('selector_id', dict)
```

```
<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myobject = {'firstName': "frederic", 'lastName': 'kavita'}
search_attrib('id01', myobject)




</script>


<body onload="brython()">

<div id="id01">
{firstName} {lastName}
</div>
                

</body>



</html>
```

## DISPLAY 2 


```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject= {"customers":[
{"CustomerName" : "Alfreds Futterkiste","City" : "Berlin","Country" : "Germany"},
{"CustomerName" : "Berglunds snabbköp","City" : "Luleå","Country" : "Sweden"},
{"CustomerName" : "Centro comercial Moctezuma","City" : "México D.F.","Country" : "Mexico"},
{"CustomerName" : "Ernst Handel","City" : "Graz","Country" : "Austria"},
{"CustomerName" : "FISSA Fabrica Inter. Salchichas S.A.","City" : "Madrid","Country" : "Spain"},
{"CustomerName" : "Galería del gastrónomo","City" : "Barcelona","Country" : "Spain"},
{"CustomerName" : "Island Trading","City" : "Cowes","Country" : "UK"},
{"CustomerName" : "Königlich Essen","City" : "Brandenburg","Country" : "Germany"},
{"CustomerName" : "Laughing Bacchus Wine Cellars","City" : "Vancouver","Country" : "Canada"},
{"CustomerName" : "Magazzini Alimentari Riuniti","City" : "Bergamo","Country" : "Italy"},
{"CustomerName" : "North/South","City" : "London","Country" : "UK"},
{"CustomerName" : "Paris spécialités","City" : "Paris","Country" : "France"},
{"CustomerName" : "Rattlesnake Canyon Grocery","City" : "Albuquerque","Country" : "USA"},
{"CustomerName" : "Simons bistro","City" : "København","Country" : "Denmark"},
{"CustomerName" : "The Big Cheese","City" : "Portland","Country" : "USA"},
{"CustomerName" : "Vaffeljernet","City" : "Århus","Country" : "Denmark"},
{"CustomerName" : "Wolski Zajazd","City" : "Warszawa","Country" : "Poland"}
]}


search_attrib("id01", myObject)



</script>




<body onload="brython()">
<select id="id01" class="w3-panel w3-yellow xw3-large">
<option py-repeat="customers">{CustomerName}</option>
</select>
    


```
## DISPLAY 3

```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject= {"customers":[
{"CustomerName":"Alfreds Futterkiste","checked":"false"},
{"CustomerName":"Ana Trujillo Emparedados y helados","checked":"checked"},
{"CustomerName":"Antonio Moreno Taquer a","checked":""},
{"CustomerName":"Around the Horn","checked":""},
{"CustomerName":"B's Beverages","checked":"checked"}
]};


search_attrib("id01", myObject)



</script>




<body onload="brython()">



<table id="id01" class="w3-table-all w3-xlarge">
        <tr py-repeat="customers">
          <td><input type="checkbox" class="w3-check" {checked}></td>
          <td>{CustomerName}</td>
        </tr>
      </table>
      






</body>


</html>



```



## DISPLAY 4

```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject= {"customers":[
{"CustomerName":"Alfreds Futterkiste","checked":"false"},
{"CustomerName":"Ana Trujillo Emparedados y helados","checked":"checked"},
{"CustomerName":"Antonio Moreno Taquer a","checked":""},
{"CustomerName":"Around the Horn","checked":""},
{"CustomerName":"B's Beverages","checked":"checked"}
]};


search_attrib("id01", myObject)



</script>




<body onload="brython()">



<table id="id01" class="w3-table-all w3-xlarge">
        <tr py-repeat="customers">
          <td><input type="checkbox" class="w3-check" {checked}></td>
          <td>{CustomerName}</td>
        </tr>
      </table>
      






</body>


</html>



```


## DISPLAY 5


```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject = {"customers":[
{"CustomerName":"Alfreds Futterkiste","Color":"w3-red"},
{"CustomerName":"Ana Trujillo Emparedados y helados","Color":"w3-green"},
{"CustomerName":"Antonio Moreno Taquer a","Color":"w3-blue"},
{"CustomerName":"Around the Horn","Color":"w3-yellow"}
]};


search_attrib("id01", myObject)



</script>




<body onload="brython()">


<table id="id01" class="w3-table-all">
        <tr py-repeat="customers" class="{Color}">
          <td>{CustomerName}</td>
        </tr>
      </table>






</body>


</html>




```

## DISPLAY 6 

```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject= {"customers":[
{"CustomerName" : "Alfreds Futterkiste","City" : "Berlin","Country" : "Germany"},
{"CustomerName" : "Berglunds snabbköp","City" : "Luleå","Country" : "Sweden"},
{"CustomerName" : "Centro comercial Moctezuma","City" : "México D.F.","Country" : "Mexico"},
{"CustomerName" : "Ernst Handel","City" : "Graz","Country" : "Austria"},
{"CustomerName" : "FISSA Fabrica Inter. Salchichas S.A.","City" : "Madrid","Country" : "Spain"},
{"CustomerName" : "Galería del gastrónomo","City" : "Barcelona","Country" : "Spain"},
{"CustomerName" : "Island Trading","City" : "Cowes","Country" : "UK"},
{"CustomerName" : "Königlich Essen","City" : "Brandenburg","Country" : "Germany"},
{"CustomerName" : "Laughing Bacchus Wine Cellars","City" : "Vancouver","Country" : "Canada"},
{"CustomerName" : "Magazzini Alimentari Riuniti","City" : "Bergamo","Country" : "Italy"},
{"CustomerName" : "North/South","City" : "London","Country" : "UK"},
{"CustomerName" : "Paris spécialités","City" : "Paris","Country" : "France"},
{"CustomerName" : "Rattlesnake Canyon Grocery","City" : "Albuquerque","Country" : "USA"},
{"CustomerName" : "Simons bistro","City" : "København","Country" : "Denmark"},
{"CustomerName" : "The Big Cheese","City" : "Portland","Country" : "USA"},
{"CustomerName" : "Vaffeljernet","City" : "Århus","Country" : "Denmark"},
{"CustomerName" : "Wolski Zajazd","City" : "Warszawa","Country" : "Poland"}
]};

search_attrib("id01", myObject)



</script>




<body onload="brython()">


<table id="id01" class="w3-table-all">
        <tr>
          <th>Customer</th>
          <th>City</th>
          <th>Country</th>
        </tr>
        <tr py-repeat="customers">
          <td>{CustomerName}</td>
          <td>{City}</td>
          <td>{Country}</td>
        </tr>
      </table>
      






</body>




```

## DISPLAY 7 


```

<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject= {"customers":[
{"CustomerName" : "Alfreds Futterkiste","City" : "Berlin","Country" : "Germany"},
{"CustomerName" : "Berglunds snabbköp","City" : "Luleå","Country" : "Sweden"},
{"CustomerName" : "Centro comercial Moctezuma","City" : "México D.F.","Country" : "Mexico"},
{"CustomerName" : "Ernst Handel","City" : "Graz","Country" : "Austria"},
{"CustomerName" : "FISSA Fabrica Inter. Salchichas S.A.","City" : "Madrid","Country" : "Spain"},
{"CustomerName" : "Galería del gastrónomo","City" : "Barcelona","Country" : "Spain"},
{"CustomerName" : "Island Trading","City" : "Cowes","Country" : "UK"},
{"CustomerName" : "Königlich Essen","City" : "Brandenburg","Country" : "Germany"},
{"CustomerName" : "Laughing Bacchus Wine Cellars","City" : "Vancouver","Country" : "Canada"},
{"CustomerName" : "Magazzini Alimentari Riuniti","City" : "Bergamo","Country" : "Italy"},
{"CustomerName" : "North/South","City" : "London","Country" : "UK"},
{"CustomerName" : "Paris spécialités","City" : "Paris","Country" : "France"},
{"CustomerName" : "Rattlesnake Canyon Grocery","City" : "Albuquerque","Country" : "USA"},
{"CustomerName" : "Simons bistro","City" : "København","Country" : "Denmark"},
{"CustomerName" : "The Big Cheese","City" : "Portland","Country" : "USA"},
{"CustomerName" : "Vaffeljernet","City" : "Århus","Country" : "Denmark"},
{"CustomerName" : "Wolski Zajazd","City" : "Warszawa","Country" : "Poland"}
]};

search_attrib("id01", myObject)



</script>




<body onload="brython()">


<table id="id01" class="w3-table-all">
        <tr>
          <th>Customer</th>
          <th>City</th>
          <th>Country</th>
        </tr>
        <tr py-repeat="customers">
          <td>{CustomerName}</td>
          <td>{City}</td>
          <td>{Country}</td>
        </tr>
      </table>
      






</body>


</html>





```


## DISPLAY 8 

```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib


myObject = {"cars": [
{"liste": "Volvo"},
{"liste": "Ford"},
{"liste": "BMW"},
{"liste": "Mercedes"}
]}

search_attrib("id01", myObject)



</script>




<body onload="brython()">
<select id="id01" class=" w3-yellow">
<option py-repeat="cars">{liste}</option>
</select>
      




</body>


</html>



```


## CONTROLLER 

```
def mycallback():
    search_attribute(selectir_id, dict)
    
include(mycallback)

```

```



<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, include
myObject= {"customers":[
{"CustomerName" : "Alfreds Futterkiste","City" : "Berlin","Country" : "Germany"},
{"CustomerName" : "Berglunds snabbköp","City" : "Luleå","Country" : "Sweden"},
{"CustomerName" : "Centro comercial Moctezuma","City" : "México D.F.","Country" : "Mexico"},
{"CustomerName" : "Ernst Handel","City" : "Graz","Country" : "Austria"},
{"CustomerName" : "FISSA Fabrica Inter. Salchichas S.A.","City" : "Madrid","Country" : "Spain"},
{"CustomerName" : "Galería del gastrónomo","City" : "Barcelona","Country" : "Spain"},
{"CustomerName" : "Island Trading","City" : "Cowes","Country" : "UK"},
{"CustomerName" : "Königlich Essen","City" : "Brandenburg","Country" : "Germany"},
{"CustomerName" : "Laughing Bacchus Wine Cellars","City" : "Vancouver","Country" : "Canada"},
{"CustomerName" : "Magazzini Alimentari Riuniti","City" : "Bergamo","Country" : "Italy"},
{"CustomerName" : "North/South","City" : "London","Country" : "UK"},
{"CustomerName" : "Paris spécialités","City" : "Paris","Country" : "France"},
{"CustomerName" : "Rattlesnake Canyon Grocery","City" : "Albuquerque","Country" : "USA"},
{"CustomerName" : "Simons bistro","City" : "København","Country" : "Denmark"},
{"CustomerName" : "The Big Cheese","City" : "Portland","Country" : "USA"},
{"CustomerName" : "Vaffeljernet","City" : "Århus","Country" : "Denmark"},
{"CustomerName" : "Wolski Zajazd","City" : "Warszawa","Country" : "Poland"}
]}

def callback():
    search_attrib("id01", myObject)


include(callback)
</script>

<body onload="brython()">
<div class="w3-amber" py-include-html="list.html"></div> 
</body>

```


## REQUEST JSON FILE 1

the file json must have the same folder as your html files

```
display_http(file, myfunction)  
search_attrib("selector_id", myobject)

```

```

<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    search_attrib("id01", myobject)


display_http("customer.json", myfunction)

</script>

<body onload="brython(1)">
<h2>Testing W3.JS with CSS</h2>
<select id="id01">
<option py-repeat="customers">{CustomerName}</option>
</select>
      


</body>


customer.json file 


{
    "customers":[
    {"CustomerName" : "Alfreds Futterkiste","City" : "Berlin","Country" : "Germany"},
    {"CustomerName" : "Berglunds snabbköp","City" : "Luleå","Country" : "Sweden"},
    {"CustomerName" : "Centro comercial Moctezuma","City" : "México D.F.","Country" : "Mexico"},
    {"CustomerName" : "Ernst Handel","City" : "Graz","Country" : "Austria"},
    {"CustomerName" : "FISSA Fabrica Inter. Salchichas S.A.","City" : "Madrid","Country" : "Spain"},
    {"CustomerName" : "Galería del gastrónomo","City" : "Barcelona","Country" : "Spain"},
    {"CustomerName" : "Island Trading","City" : "Cowes","Country" : "UK"},
    {"CustomerName" : "Königlich Essen","City" : "Brandenburg","Country" : "Germany"},
    {"CustomerName" : "Laughing Bacchus Wine Cellars","City" : "Vancouver","Country" : "Canada"},
    {"CustomerName" : "Magazzini Alimentari Riuniti","City" : "Bergamo","Country" : "Italy"},
    {"CustomerName" : "North/South","City" : "London","Country" : "UK"},
    {"CustomerName" : "Paris spécialités","City" : "Paris","Country" : "France"},
    {"CustomerName" : "Rattlesnake Canyon Grocery","City" : "Albuquerque","Country" : "USA"},
    {"CustomerName" : "Simons bistro","City" : "København","Country" : "Denmark"},
    {"CustomerName" : "The Big Cheese","City" : "Portland","Country" : "USA"},
    {"CustomerName" : "Vaffeljernet","City" : "Århus","Country" : "Denmark"},
    {"CustomerName" : "Wolski Zajazd","City" : "Warszawa","Country" : "Poland"}
    ]}
    



```

## REQUEST JSON 2


```
<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    search_attrib("id01", myobject)


display_http("customer.json", myfunction)

</script>

<body onload="brython(1)">
<h2>Testing W3.JS with CSS</h2>
<table id="id01" class="w3-table-all">
    <tr>
      <th>Customer</th>
      <th>City</th>
      <th>Country</th>
    </tr>
    <tr w3-repeat="customers">
      <td>{CustomerName}</td>
      <td>{City}</td>
      <td>{Country}</td>
    </tr>
  </table>


</body>


```


## REQUEST JSON 3

```


<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    search_attrib("id01", myobject)


display_http("customer.json", myfunction)

</script>

<body onload="brython(1)">
<table id="id01" class="w3-table-all">
    <tr>
      <th>Customer</th>
      <th>City</th>
      <th>Country</th>
    </tr>
    <tr py-repeat="customers">
      <td>{CustomerName}</td>
      <td>{City}</td>
      <td>{Country}</td>
    </tr>
  </table>


</body>
```

## REQUEST JSON 4 


```

<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    search_attrib("id01", myobject)


display_http("cd.json", myfunction)

</script>

<body onload="brython(1)">
<table id="id01" class="w3-table-all">
    <tr>
      <th>Title</th>
      <th>Artist</th>
      <th>Price</th>
    </tr>
    <tr py-repeat="cd">
      <td>{title}</td>
      <td>{artist}</td>
      <td>{price}</td>
    </tr>
  </table>
  


</body>


cd.json file :

  "cd" : [
    { "title" : "Empire Burlesque", "artist" : "Bob Dylan", "price" : "10.90" },
    { "title" : "Hide your heart", "artist" : "Bonnie Tyler", "price" : "9.90" },
    { "title" : "Greatest Hits", "artist" : "Dolly Parton", "price" : "9.90" },
    { "title" : "Still got the blues", "artist" : "Gary Moore", "price" : "10.20" },
    { "title" : "Eros", "artist" : "Eros Ramazzotti", "price" : "9.90" },
    { "title" : "One night only", "artist" : "Bee Gees", "price" : "10.90" },
    { "title" : "Sylvias Mother", "artist" : "Dr.Hook", "price" : "8.10" }
   ]
}


```


## REQUEST JSON 5

```
<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    search_attrib("id01", myobject)


display_http("cd.json", myfunction)  

</script>

<body onload="brython(1)">
<h2>Testing W3.JS with CSS</h2>
<table id="id01" class="w3-table-all">
    <tr>
      <th>Title</th>
      <th>Artist</th>
      <th>Price</th>
    </tr>
    <tr py-repeat="cd">
      <td>{title}</td>
      <td>{artist}</td>
      <td>{price}</td>
    </tr>
  </table>
  


</body>




```
 
## CONTROLLER + REQUEST JSON FILE 

The json file must be in the same folder as your html files.


```
search_attribute(selector_id, dict)
display_http(file, function)
```

```
<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    total = 0
    cal = myobject['cd']
    for x in cal:
        total += float(x['price'])
    myobject['total'] = total
    search_attrib("id01", myobject)


display_http("cd.json", myfunction)

</script>

<body onload="brython(1)">
<table id="id01" class="w3-table-all">
    <tr>
      <th>Title</th>
      <th>Artist</th>
      <th>Price</th>
    </tr>
    <tr py-repeat="cd">
      <td>{title}</td>
      <td>{artist}</td>
      <td>{price}</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>{total}</td>
      </tr>
  </table>
  


</body>



cd.json file :

  "cd" : [
    { "title" : "Empire Burlesque", "artist" : "Bob Dylan", "price" : "10.90" },
    { "title" : "Hide your heart", "artist" : "Bonnie Tyler", "price" : "9.90" },
    { "title" : "Greatest Hits", "artist" : "Dolly Parton", "price" : "9.90" },
    { "title" : "Still got the blues", "artist" : "Gary Moore", "price" : "10.20" },
    { "title" : "Eros", "artist" : "Eros Ramazzotti", "price" : "9.90" },
    { "title" : "One night only", "artist" : "Bee Gees", "price" : "10.90" },
    { "title" : "Sylvias Mother", "artist" : "Dr.Hook", "price" : "8.10" }
   ]
}





```


## CONTROLLER  + REQUEST JSON ANOTHER EXAMPLE

```

<script type="text/python">
from browser import document as doc 
from pyfram import search_attrib, display_http



def myfunction(myobject):
    maarry = myobject['customers']
    for i  in range(len(maarry)):
        maarry[i]["CustomerName"] = maarry[i]["CustomerName"].upper()
    search_attrib("id01", myobject)


display_http("customer.json", myfunction)

</script>

<body onload="brython(1)">
<ul id="id01">
    <li py-repeat="customers">{CustomerName}</li>
  </ul>
  


</body>




js.customer file :


{
    "customers":[
    {"CustomerName" : "Alfreds Futterkiste","City" : "Berlin","Country" : "Germany"},
    {"CustomerName" : "Berglunds snabbköp","City" : "Luleå","Country" : "Sweden"},
    {"CustomerName" : "Centro comercial Moctezuma","City" : "México D.F.","Country" : "Mexico"},
    {"CustomerName" : "Ernst Handel","City" : "Graz","Country" : "Austria"},
    {"CustomerName" : "FISSA Fabrica Inter. Salchichas S.A.","City" : "Madrid","Country" : "Spain"},
    {"CustomerName" : "Galería del gastrónomo","City" : "Barcelona","Country" : "Spain"},
    {"CustomerName" : "Island Trading","City" : "Cowes","Country" : "UK"},
    {"CustomerName" : "Königlich Essen","City" : "Brandenburg","Country" : "Germany"},
    {"CustomerName" : "Laughing Bacchus Wine Cellars","City" : "Vancouver","Country" : "Canada"},
    {"CustomerName" : "Magazzini Alimentari Riuniti","City" : "Bergamo","Country" : "Italy"},
    {"CustomerName" : "North/South","City" : "London","Country" : "UK"},
    {"CustomerName" : "Paris spécialités","City" : "Paris","Country" : "France"},
    {"CustomerName" : "Rattlesnake Canyon Grocery","City" : "Albuquerque","Country" : "USA"},
    {"CustomerName" : "Simons bistro","City" : "København","Country" : "Denmark"},
    {"CustomerName" : "The Big Cheese","City" : "Portland","Country" : "USA"},
    {"CustomerName" : "Vaffeljernet","City" : "Århus","Country" : "Denmark"},
    {"CustomerName" : "Wolski Zajazd","City" : "Warszawa","Country" : "Poland"}
    ]}
    
```
















