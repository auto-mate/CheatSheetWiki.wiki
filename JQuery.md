# JQuery  

[\$.post](#post)  
[\$.post No Async](#post-no-async)  

## \$.post

A function to Get Data [e.g an HTML table] from a php file that requires POST inputs f0 f1 etc...  
The data is posted to "dataSourceFile.php" with $.post().

    function updateFromLookup(inputIDs,outputID,dataSourceFile) {

	 //where  inputIDs 		as an array e.g ['a','b','c'] or z where z=[1,2,3] etc 
	 //       outputID 		as ID of Output Tag as Str,
	 //       dataSourceFile 	as the filename of the php file to return data from
	 // NB	 
	 // Field Names for $_POST[''] are $_POST['f0'],$_POST['f1']..... 
 
         //Build Post Data in the correct format  
         //=====================================  	 	
         $postData={};		
         for (i=0;i<inputIDs.length;i++)	{  
           $postData["f"+i]=  $("#" + inputIDs[i]).val();  
         }	 	 	  
	 
         $postFile=dataSourceFile;  

         // returned data [e.g. HTML Table] is returned to the Tag with the "outputID" and its HTML replaced with the returned "Data"  
         // =========================================================================================================================  
         $.post($postFile,$postData,  
            function(data, status){  
              $("#" + outputID).html(data);  
            });  

    }  



## \$.post No Async

    $.ajax({type: 'POST',  
             url: 'address\file.php',   
            data: {PostName2:PostVariable1, PostName2:PostVariable2},   
        dataType: 'text',    
      beforeSend: function() {$('#spinner').show();},  
         success: function(data) {  
                      $('#someDiv').innerHTML=data;  
                      $('#spinner').hidew();  
                  }  
           async: false  
    });  