# HTML
<xmp> For Code! </xmp>

######################

body {
	background-color:aliceblue;
	color:darkslateblue;
}

.btn_ah_01 {
	background-color:darkcyan;
	color:wheat;
}

############################

<!DOCTYPE html>
<html>
<head>
<title>Attrition</title>
<meta name="author" content="Andrew" >
<meta name="date" content="2017-11-05T12:48:14+0000" >
<meta name="copyright" content="">
<meta name="keywords" content="">
<meta name="description" content="">
<meta name="ROBOTS" content="NOINDEX, NOFOLLOW">
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<meta http-equiv="content-type" content="application/xhtml+xml; charset=UTF-8">
<meta http-equiv="content-style-type" content="text/css">
<meta http-equiv="expires" content="0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<link rel="stylesheet" href="attr.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

</head>
<body>
<div style="padding-top:10%;"class="container">
  
  <h2 style="text-align:center;">Attrition</h2>
  <form class="form-horizontal " action="/action_page.php">
    <div class="form-group">
      <label class="control-label col-sm-4" for="email">User ID:</label>
      <div class="col-sm-4">
        <input type="text" class="form-control" id="uid" placeholder="UID">
      </div>
    </div>
    <div class="form-group">
      <label class="control-label col-sm-4" for="pwd">Password:</label>
      <div class="col-sm-4">          
        <input type="password" class="form-control" id="pwd" placeholder="Enter password">
      </div>
    </div>
    <div class="form-group">        
      <div class="col-sm-offset-4 col-sm-4">
        <div class="checkbox">
          <label><input type="checkbox" name="remember"> Remember me</label>
        </div>
      </div>
    </div>
    <div class="form-group">        
      <div class="col-sm-offset-4 col-sm-4">
        <button type="submit" class="btn btn_ah_01">Login</button>
      </div>
    </div>
  </form>
</div>

</body>
</html>

###################################################

<!DOCTYPE html>
<html>
<head>
<title></title>
<meta name="author" content="Andrew" >
<meta name="date" content="2017-11-05T15:05:34+0000" >
<meta name="copyright" content="">
<meta name="keywords" content="">
<meta name="description" content="">
<meta name="ROBOTS" content="NOINDEX, NOFOLLOW">
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<meta http-equiv="content-type" content="application/xhtml+xml; charset=UTF-8">
<meta http-equiv="content-style-type" content="text/css">
<meta http-equiv="expires" content="0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<link rel="stylesheet" href="attr.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

</head>
<body>

<nav class="navbar navbar-inverse">
  <div class="container-fluid">
    <div class="navbar-header">
      <a class="navbar-brand" href="#">Attrition</a>
    </div>
    <ul class="nav navbar-nav">
      <li class="active"><a href="#">Raise Request</a></li>
      <li><a href="#">View/Confirm Pick</a></li>
      <li><a href="#">View/Confirm Delivery</a></li>
      <li><a href="#">View/Confirm Receipt</a></li>
    </ul>
  </div>
</nav>


<div style=""class="container">
 
<h2 style="text-align:center;">Parts Confirm Receipt</h2>

<div class="container">
  <div class="table-responsive">          
  <table class="table table-striped table-hover">
    <thead>
      <tr>
        <th>Date/Time Despatched</th>
        <th>Unique Ref</th>
		  <th>Line</th>        
        <th>Parts</th>
        <th>Qty(s)</th>
        <th>Elapsed Despatch Time</th>
        <th>Confirm Receipt</th>
      </tr>
    </thead>
    <tbody>
      <tr class="danger">
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>      
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr class="warning">
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Receipt</button></td>
      </tr>
      
    </tbody>
  </table>
  </div>
</div>

<div class="btn-group">
  <button type="button" class="btn btn-primary">First <<</button>
  <button type="button" class="btn btn-primary">Previous <</button>
  <button type="button" class="btn btn-primary">Next ></button>
  <button type="button" class="btn btn-primary">Last >></button>
</div>

</body>
</html>

###############################################

<!DOCTYPE html>
<html>
<head>
<title></title>
<meta name="author" content="Andrew" >
<meta name="date" content="2017-11-05T14:39:47+0000" >
<meta name="copyright" content="">
<meta name="keywords" content="">
<meta name="description" content="">
<meta name="ROBOTS" content="NOINDEX, NOFOLLOW">
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<meta http-equiv="content-type" content="application/xhtml+xml; charset=UTF-8">
<meta http-equiv="content-style-type" content="text/css">
<meta http-equiv="expires" content="0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<link rel="stylesheet" href="attr.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

</head>
<body>
<div style=""class="container">
  
<h2 style="text-align:center;">Parts Awaiting Despatch</h2>

<div class="container">
  <div class="table-responsive">          
  <table class="table table-striped table-hover">
    <thead>
      <tr>
        <th>Date/Time Raised</th>
        <th>Unique Ref</th>
		  <th>Line</th>        
        <th>Parts</th>
        <th>Qty(s)</th>
        <th>Elapsed Time From Pick</th>
        <th>Confirm Despatch</th>
      </tr>
    </thead>
    <tbody>
      <tr class="danger">
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr class="warning">
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>line ref</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>33:23:14</td>
        <td><button>Confirm Despatch</button></td>
      </tr>
      
    </tbody>
  </table>
  </div>
</div>

<div class="btn-group">
  <button type="button" class="btn btn-primary">First <<</button>
  <button type="button" class="btn btn-primary">Previous <</button>
  <button type="button" class="btn btn-primary">Next ></button>
  <button type="button" class="btn btn-primary">Last >></button>
</div>

</body>
</html>

#################################################

<!DOCTYPE html>
<html>
<head>
<title></title>
<meta name="author" content="Andrew" >
<meta name="date" content="2017-11-05T14:40:14+0000" >
<meta name="copyright" content="">
<meta name="keywords" content="">
<meta name="description" content="">
<meta name="ROBOTS" content="NOINDEX, NOFOLLOW">
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<meta http-equiv="content-type" content="application/xhtml+xml; charset=UTF-8">
<meta http-equiv="content-style-type" content="text/css">
<meta http-equiv="expires" content="0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<link rel="stylesheet" href="attr.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

</head>
<body>
<div style=""class="container">
  
<h2 style="text-align:center;">Parts Awaiting Pick</h2>

<div class="container">
  <div class="table-responsive">          
  <table class="table table-striped table-hover">
    <thead>
      <tr>
        <th>Date/Time Raised</th>
        <th>Unique Ref</th>
        <th>Parts</th>
        <th>Qty(s)</th>
        <th>Serial No</th>
        <th>Order No</th>
        <th>Elapsed Time</th>
        <th>Confirm</th>
      </tr>
    </thead>
    <tbody>
      <tr class="danger">
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr class="warning">
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      <tr>
        <td>01/01/2018 10:34:01</td>
        <td>123456789</td>
        <td>1234567891234567</td>
        <td>12345</td>
        <td>1234567890</td>
        <td>1234567890</td>
        <td>33:23:14</td>
        <td><button>Confirm Pick</button></td>
      </tr>
      
    </tbody>
  </table>
  </div>
</div>

<div class="btn-group">
  <button type="button" class="btn btn-primary">First <<</button>
  <button type="button" class="btn btn-primary">Previous <</button>
  <button type="button" class="btn btn-primary">Next ></button>
  <button type="button" class="btn btn-primary">Last >></button>
</div>

</body>
</html>

##############################################

<!DOCTYPE html>
<html>
<head>
<title></title>
<meta name="author" content="Andrew" >
<meta name="date" content="2017-11-05T14:46:20+0000" >
<meta name="copyright" content="">
<meta name="keywords" content="">
<meta name="description" content="">
<meta name="ROBOTS" content="NOINDEX, NOFOLLOW">
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<meta http-equiv="content-type" content="application/xhtml+xml; charset=UTF-8">
<meta http-equiv="content-style-type" content="text/css">
<meta http-equiv="expires" content="0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<link rel="stylesheet" href="attr.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

</head>
<body>
<div style=""class="container">
  
  <h2 style="text-align:center;">Raise Attrition Request</h2>
  <form class="form-horizontal " action="/action_page.php">

    <div class="form-group">
      <label class="control-label col-sm-4" for="uid">User ID:</label>
      <div class="col-sm-4">
        <input type="text" class="form-control" id="uid" placeholder="Enter email" name="email">
      </div>
    </div>
    
    <div class="form-group">
      <label class="control-label col-sm-4" for="prodline">Production Line:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="prodline" placeholder="Production Line." name="prodline">
      </div>
    </div>

    <div class="form-group">
      <label class="control-label col-sm-4" for="mtl">Material:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="mtl" placeholder="Material." name="mtl">
      </div>
      <div class="col-sm-1">          
        <button class="btn btn-warning">Additional Materials</button>
      </div>
    </div>

    <div class="form-group">
      <label class="control-label col-sm-4" for="ono">Order No:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="ono" placeholder="Order No." name="ono">
      </div>
    </div>

    <div class="form-group">
      <label class="control-label col-sm-4" for="qty">Quantity:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="qty" placeholder="Quantity." name="qty">
      </div>
    </div>

    <div class="form-group">
      <label class="control-label col-sm-4" for="batch">Batch:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="batch" placeholder="Batch." name="batch">
      </div>
    </div>


    <div class="form-group">
      <label class="control-label col-sm-4" for="rsn">Reason:</label>
      <div class="col-sm-4">          
			<!--         
        <input type="text" class="form-control" id="rsn" placeholder="Reason." name="rsn">
			-->
         <select class="form-control" id="rsn" placeholder="Reason." name="rsn">
         <option>Damaged Item</option>
         <option>Missing Item</option>
         </select>
         
         
      </div>
    </div>

    <div class="form-group">
      <label class="control-label col-sm-4" for="rsntxt">Reason Detail:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="rsntxt" placeholder="Reason Text." name="rsntxt">
      </div>
    </div>

    <div class="form-group">
      <label class="control-label col-sm-4" for="ref">Unique Ref:</label>
      <div class="col-sm-4">          
        <input type="text" class="form-control" id="ref" placeholder="Reference No." name="ref">
      </div>
    </div>


    <div class="form-group">        
      <div class="col-sm-offset-4 col-sm-4">
        <button type="submit" class="btn btn_ah_01">Submit Request</button>
      </div>
    </div>

  </form>
</div>

</body>
</html>

