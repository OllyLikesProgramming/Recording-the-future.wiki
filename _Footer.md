### **Figure 1.01 (Pictures aren't working)**

 <label for="fname">First name:</label>
 <input type="text" id="fname" name="fname"><br><br>
<center><input type="submit" value="Launch"></center>


### **Figure 1.02 **
function myFunction() {
var queryString = window.location.search;
var searchParams = new URLSearchParams(queryString);
var firstname = searchParams.get("fname")
var country_born = searchParams.get("country")

document.getElementById("fn").value = firstname;
document.getElementById("country").value = country_born;

}

function alertFunction(){
    
        var var1 = new Querystring();
    var var2 = qs.get("playername")