Welcome to the C$WP wiki!
=========================


<PRINTLN>("<br>");
  <PRINTLN>("<br>");
  <PRINTLN>("<br>");
  <PRINTLN>("<br>");
  <PRINTLN>("<br>");
  <PRINTLN>("<br>");



<PRINTLN>("</form>");

<PRINTLN>("<p align=right><font size=3 color=blue>Electricity  accountant  Signature</font></p>"); 



<PRINTLN>("</html>");
      
 


String g = WDBASQL.WDBASQLS("datastores", "USEDATABASE", "dbpwds", "C:\\Programs\\WNOSQL\\WNOSQLProgramfiles\\WNOSQL-cod");

           


          String   t = WDBASQL.WDBASQLS("dbuser", "dbpwds", 1, "wilmix78", "wilmix78", 1, 5, g);



//String q = "CREATETABLE from electricitybill 0 to 0 , 1 to 5 ?= 6639 By 6639 f(x) : {SNO,LNO,BILLDETAILS,UNITS}: {} :{2,4}";

  //wdbaconn.WDBAQUERY(q);




Char  c= ' ';

ArrayList  datas1=WDBASQL.Query("TABLESIZE()","electricitybill","0",null,19,"","", null,"",0,"","",c,null,t,1,5);



String t1="";

t1=armg.get(0).ToString()+","+armg.get(1).ToString()+","+armg.get(2).ToString()+","+armg.get(3).ToString();

String  s12 ="INSERTINTO from electricitybill 0 to "+datas1.size()+" , 1 to 5 ?= A By 1 1 : {0} : {"+t1+"} : {0}";


  wdbaconn.WDBAQUERY(s12);







		
}


}

}


BILL.html
=============
<html>
  <head>
    <title>Electricity Bill Calculation</title>
    <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  
<style>
form {
    border: 3px solid #f1f1f1;
}

input[type=text], input[type=password] {
    width: 100%;
    padding: 12px 20px;
    margin: 8px 0;
    display: inline-block;
    border: 1px solid #ccc;
    box-sizing: border-box;
}

button {
    background-color: #4CAF50;
    color: white;
    padding: 14px 20px;
    margin: 8px 0;
    border: none;
    cursor: pointer;
    width: 100%;
}

button:hover {
    opacity: 0.8;
}

.cancelbtn {
    width: auto;
    padding: 10px 18px;
    background-color: #f44336;
}

.imgcontainer {
    text-align: center;
    margin: 24px 0 12px 0;
}

img.avatar {
    width: 40%;
    border-radius: 50%;
}

.container {
    padding: 16px;
}

span.psw {
    float: right;
    padding-top: 16px;
}

/* Change styles for span and cancel button on extra small screens */
@media screen and (max-width: 300px) {
    span.psw {
       display: block;
       float: none;
    }
    .cancelbtn {
       width: 100%;
    }
}
</style>

  </head>

  <body class="fancy" bgcolor=pink>
<form action="http://localhost:8090/Jquerytest.j$" method="post" >



<div id="pageContainer">
     
      <div id="pageContent">

        <div id="chaptersAccordion">

            <h2><a href="#chapter1">ELECTRICITY BILL CALCULATION</a></h2>
            <div class="container">
              

<p>Enter  Your SNO: <input type="text" name="Sno" size="25" /></p>
<p>Enter your L.N.O : <input type="text" name="Lno" size="15"/></p>

<p>Kindly  Enter  Bill  Details : <input type="text" name="Billdetails" size="100"/></p>
<p>UNITS USED  : <input type="text" name="Units" size="15"/></p>




            </div>



             <div class="container" style="background-color:#f1f1f1">
              <input type="submit" name="CALCULATE" value="CALCULATE">
<input type="reset" name="Clear">
            </div>

 <div class="container" style="background-color:#f1f1f1">
         
<a href=http://localhost:8090/list.j$> Click here  to  view  ELECTRICITY BILL CUSTOMERS ...

            </div>



</form>

</body>
</html>

Advantages
============

=>It  saves  time  and  cost

=>It has  automatic  garbic  collection.


=>It  is  a  pure  oops  language.

=>It  is  a  Loosely  coupled  webapplication. ie)   C$WP

=>It  has   attraction  syntax.

=>Includes  all  advantages of  java

=>It  is  also   focused  for  enterprise  design

=>It  accepts   webassembly  format.
=> learnable   and  used  with J$
=> SAVES  time  and cost...

