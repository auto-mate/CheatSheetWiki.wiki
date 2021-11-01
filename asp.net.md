* [Read Post Data](#read-postdata)  


## Read Post Data

            if ( this.Page.Request.Form.AllKeys.Length > 0 )
            {
                // Just Look at first posted item
                //////////////////////////////////
                string   postDataName = this.Page.Request.Form.GetKey( 0 );
                string[] postDataVal  = this.Page.Request.Form.GetValues( 0 );
            }
