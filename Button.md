
Button Widget is defined in HTML.vb, use     

1. Function Button("Title", "Action")
2. Function Button("Title", "Action", "Translate")
3. Function Button("Title", "Action", "Style")
4. Function Button("Title", "Action", "Style", "Translate")
5. Function Button("Icon", "Action")
6. Function Button("Icon", "Action", "Style")
7. Function Button("Title", "Icon", "Action")
8. Function Button("Title", "Icon", "Action", "Style")
9. Function Button("Title","Icon","Action","Style","Translate As Boolean")
 
------   

##### Normal Button : Two parameters.
![Normal Button](http://i4.tietuku.com/e046af4da3b22358.png)
###### Example    
`
    Response.Write(myEWS.HTML.Button("Prev Search", "ActionButton"))   
`

------   

##### Has Icon
![Has Icon](http://i4.tietuku.com/efe9ad87685eec50.png)
###### Example
`
	Response.Write(myEWS.Button("Audit", BC_HTML.Icons.Audit, "#"))
`
 
------   

##### Add Button 
![Add Button](http://i4.tietuku.com/b2bfd03e548547e0.png)
###### Example    
`
    Response.Write(myEWS.HTML.Button("Add Customers", "#", "ActionButtonExcel"))   
`   

------   

##### Export Button 
![Add Button](http://i4.tietuku.com/937d5b576fd560b4.png)
###### Example    
`
    Response.Write(myEWS.HTML.Button("Export", BC_HTML.Icons.Export, "#"))   
`  

------  

##### Create Report Button 
![Add Button](http://i4.tietuku.com/2d027c0dee2a6f3f.png)
###### Example    
`
    Response.Write(myEWS.HTML.Button("Create Report", "#", "ActionButtonAttention"))   
`  


