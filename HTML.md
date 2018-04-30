[GET](#get)  
[XMP](#xmp)  
[Mermaid Example](#mermaid-example)  

## Get
    http://...... or 
    http://.....?x=y or 
    http://.....?x=y&a=b or 

## xmp
    <xmp> For Code! </xmp>  

## Mermaid Example
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="utf-8">
      
    </head>
    <body>
      <div class="mermaid" id="mm1" style="-ms-zoom:100%;">
      graph LR
          A[Daily Run Job:] --> |Batch File Load Background|B[Wait]
          B --> C[Daily Run Job:]
          C --> |Batch File Scans For Complete Jobs And Downloads| D[Upload to Server];
      </div>
      <p>Additional Text Etc</p>   
      <div class="mermaid" id="mm2" style="-ms-zoom:100%;">
            graph TB
            A[<b>Daily Run Job:</b><br><i>Batch File Load<br> Background</i>] --> B[Wait]
            B-->C[<b>Daily Run Job:</b><br><i>Batch File Scans For Complete<br> Jobs And Downloads</i>]
            C-->D[Upload to Server];
      </div>
      <script src="https://unpkg.com/mermaid@8.0.0-rc.6/dist/mermaid.min.js"></script>
      <!-- htmlLabels:false for ie but <br> etc fails!!!-->
      <script>mermaid.initialize({startOnLoad:true,flowchart:{htmlLabels:true}});</script>
    </body>
    </html>
