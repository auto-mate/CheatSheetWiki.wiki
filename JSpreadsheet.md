# JSpreadsheet or JExcel

Example

    <html>
      <head>
      <!-- jsuites version 3.9.9  -->
      <!-- jexcel  version 4.5.0  -->
      <script src="../frameworks/ce-master/ce-master/dist/jexcel.js"></script>
      <script src="../frameworks/jsuites/jsuites-3.9.9/dist/jsuites.js"></script>
      <link rel="stylesheet" href="../frameworks/ce-master/ce-master/dist/jexcel.css" type="text/css" />
      <link rel="stylesheet" href="../frameworks/jsuites/jsuites-3.9.9/dist/jsuites.css" type="text/css" />
      <link rel="stylesheet" type="text/css" href="https://fonts.googleapis.com/css?family=Material+Icons" />
      <style>
      .ahFunc {
        margin-left: 10%;
        width:80%;
      }
      </style>
    </head>
    <body>
      <!-- LOCATION FOR SPREADSHEET  -->
      <div id="spreadsheet"></div>

      <script>

      var changed=function(instance,e) {
        console.log("changed");
        console.log("changed Col: "+e.cellIndex);
        console.log("changed Row: "+e.parentElement.rowIndex);
      }

      var selection=function(instance) {        
        console.log("Selected Col: " + instance.getElementsByClassName("highlight-selected")[0].cellIndex);
        console.log("Selected Row: " + instance.getElementsByClassName("highlight-selected")[0].parentElement.rowIndex);
      }

      /* DATA FOR SHEET 1 */
      var data1 = [
          [ 'Crayons Crayola only (No Rose Art)', 2, '5.01', '=B1*C1' ],
          [ 'Colored Pencils Crayola only', 2, '4.41', '=B2*C2' ],
          [ 'Expo Dry-erase Markers Wide', 4, '3.00', '=B3*C3' ],
          [ 'Index Cards Unlined', 3, '6.00', '=B4*C4' ],
          [ 'Tissues', 10, '1.90', '=B5*C5' ],
          [ 'Ziploc Sandwich-size Bags', 5, '1.00', '=B6*C6' ],
          [ 'Thin Markers Crayola only', 2, '3.00', '=B7*C7' ],
          [ 'Highlighter', 4, '1.20', '=B8*C8' ],
          [ 'Total', '=SUM(B1:B8)', '=ROUND(SUM(C1:C8), 2)', '=SUM(D1:D8)' ],
      ];

      /* COLUMN STYLE FOR SHEET 1 */
      columns1 = [
              { type: 'text', title:'Product', width:'300',readOnly:true },
              { type: 'dropdown', title:'Qtd', width:'80',source:['1','2','3'] },
              { type: 'text', title:'Price', width:'100', mask:'#.##,00', decimal:',' },
              { type: 'text', title:'Total', width:'100' },]

      
      /* DATA FOR SHEET 2 */
      var data2 = [
                    [ 'AA', 20, '15.01', '=B1*C1' ],
                    [ 'BB', 20, '14.41', '=B2*C2' ],
                    [ 'CC', 40, '13.00', '=B3*C3' ],
                    [ 'DD', 30, '16.00', '=B4*C4' ],
                    [ 'EE', 1,  '0.90',  '=B5*C5',,,,,'=SUM(C1:D4)' ],
                    [ 'FF', 50, '11.00', '=B6*C6' ],
                    [ 'GG', 20, '13.00', '=B7*C7' ],
                    [ 'HH', 40, '11.20', '=B8*C8' ],
                    [ 'Total', '=SUM(B1:B8)', '=ROUND(SUM(C1:C8), 2)', '=SUM(D1:D8)' ],
                ];

      /* COMBINED DATA FOR TOTAL WORKBOOK  */            
      var sheets = [
          {
              sheetName: 'D1',
              csvFileName:'D1',
              //MIN COLS AND ROWS  FOR THIS SHEET
              minDimensions:[60,80],
              //LOAD DATA
              data:data1,
              // COL STYLE FOR THIS SHEET
              columns:columns1,
              // FREEZE COUNT
              freezeColumns:2,        
              tableOverflow: true,
              tableWidth:'1700px',    
              tableHeight:'1000px',    
              onchange: changed,
              onselection:selection,
              // RUN ON UPDATED
              updateTable:function(instance, cell, col, row, val, label, cellName) {
              
                if (cell.innerHTML == 'Total') {
                    // SET ROW BACK COLOR
                    cell.parentNode.style.backgroundColor = '#fffaa3';                
                }
                
                if (cell.parentElement.children[1].innerText=="Total") {        
                  cell.classList.add('readonly');
                  // OVERIDE CLASS FOR BORDERS
                  cell.style.borderTop    = "solid";
                  cell.style.borderBottom = "solid";
                  cell.style.borderLeft   = "none";
                  cell.style.borderRight  = "none";
                  cell.style.borderColor  = "black";
                }

                if (col == 3) {
                    if (parseFloat(label) > 10) {
                        cell.style.color = 'red';
                    }  else {
                        cell.style.color = 'green';
                    }
                }
            },
          },
          {
              sheetName: 'D2',
              csvFileName:'D2',
              allowComments:true,
              minDimensions:[40,60],
              data:data2,
              toolbar:[
                {
                    type: 'i',
                    content: 'undo',
                    onclick: function() {
                      jspreadsheet.current.undo();
                    }
                },
                {
                    type: 'i',
                    content: 'redo',
                    onclick: function() {
                      jspreadsheet.current.redo();
                    }
                },
                {
                    type: 'i',
                    content: 'save',
                    onclick: function () {
                      jspreadsheet.current.download();
                    }
                },
                {
                    type: 'select',
                    k: 'font-family',
                    v: ['Arial','Verdana']
                },
                {
                    type: 'select',
                    k: 'font-size',
                    v: ['9px','10px','11px','12px','13px','14px','15px','16px','17px','18px','19px','20px']
                },
                {
                    type: 'i',
                    content: 'format_align_left',
                    k: 'text-align',
                    v: 'left'
                },
                {
                    type:'i',
                    content:'format_align_center',
                    k:'text-align',
                    v:'center'
                },
                {
                    type: 'i',
                    content: 'format_align_right', 
                    k: 'text-align',
                    v: 'right'
                },
                {
                    type: 'i',
                    content: 'format_bold',
                    k: 'font-weight',
                    v: 'bold'
                },
                {
                    type: 'color',
                    content: 'format_color_text',
                    k: 'color'
                },
                {
                    type: 'color',
                    content: 'format_color_fill',
                    k: 'background-color'
                },

                // ADDED TO SAMPLE 
                {
                  type: 'i',
                  content: 'gesture',
                    onclick: function() {                        
                        for (i = 0; i < jspreadsheet.current.highlighted.length; i++ ) {
                          rowToRand = jspreadsheet.current.highlighted[i].attributes[1].value; 
                          colToRand =  jspreadsheet.current.highlighted[i].attributes[0].value;
                          jspreadsheet.current.setValueFromCoords(colToRand,rowToRand,"=RAND()");
                        }
                    }
                },

                {
                  type: 'i',
                  content: 'refresh',
                    onclick: function() {                        
                      jspreadsheet.current.refresh();
                    }
                },

                {

                  type: 'i',
                  content: 'functions',
                  onclick: function() {                        

                  var sheetName = "\""+jspreadsheet.current.getConfig().csvFileName+"\"";

                  nE = document.createElement('DIV');
                  nE.id="SF";
                  nE.style.position = 'absolute';
                  nE.style.zIndex   = 100;
                  nE.style.top      = jspreadsheet.current.highlighted[0].offsetTop+"px";
                  nE.style.left     = jspreadsheet.current.highlighted[0].offsetLeft+jspreadsheet.current.highlighted[0].offsetWidth+"px";
                  nE.style.width    = '10%';
                  nE.style.height   = '150px';
                  nE.style.backgroundColor = 'lightgrey';
                  nE.style.borderRadius = '1%';
                  nE.style.boxShadow    = '4px 3px 15px 2px';

                  var row=jspreadsheet.current.highlighted[0].attributes[1].value; 
                  var col=jspreadsheet.current.highlighted[0].attributes[0].value; 

                  nE.innerHTML="<h3 class='ahFunc' >Select Function</h3>"+
                              "<SELECT class='ahFunc'><option>SUM</option><option>SUMIF</option></SELECT>"+
                              "<br><button class='ahFunc' onclick='AddFunction("+sheetName+","+row+","+col+")'>Add</button>" + 
                              "<br><button class='ahFunc' onclick='CancelAddFunction()'>Cancel</button>";
                  document.getElementById('spreadsheet').appendChild(nE)  ; //must be in container

                  }
                     
                },


            ],
          }
      ];

      /* CREATE SPREADSHEET */
      jspreadsheet.tabs(document.getElementById('spreadsheet'), sheets);

      /* DISPLAY SHEET DATA AS JSON DATA IN CONSOLE */
      for ( i = 0; i < sheets.length; i++ ) {
        console.log(JSON.stringify( sheets[i].data ))
      }


      function loadNewData() {
        jspreadsheet.current.setData([{"0":"10.8"},{"0":"10.7"},{"0":"=SUM(A1:A2)"}]);
      }

      function AddFunction(sheetName,row,col) {   
        for (n = 1; n < jexcel.length; n++ ) {
          if (document.getElementById('spreadsheet').jexcel[n].getConfig().csvFileName == sheetName) {
            sheetRef=n;
          }
        }
        document.getElementById('spreadsheet').jexcel[sheetRef].setValueFromCoords(col,row,"="+document.getElementById("SF").getElementsByTagName("select")[0].value+"()");        
        document.getElementById("SF").remove();
      }

      function CancelAddFunction() {
        //jspreadsheet.current.highlighted[i].attributes[1].value; 
        //jspreadsheet.current.highlighted[i].attributes[0].value; 
        document.getElementById("SF").remove();
      }

      </script>
    </body>
    </html>