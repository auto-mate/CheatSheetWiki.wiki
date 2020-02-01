## Javascript Extension
### File extension.js

See especialy parts underlined with #####....


    // The module 'vscode' contains the VS Code extensibility API
    // Import the module and reference it with the alias vscode in your code below
    const vscode = require('vscode');

    // this method is called when your extension is activated
    // your extension is activated the very first time the command is executed

    /**
     * @param {vscode.ExtensionContext} context
     */
    function activate(context) {

      // Use the console to output diagnostic information (console.log) and errors (console.error)
      // This line of code will only be executed once when your extension is activated
      console.log('Congratulations, your extension "AH01" is now active!');

      // The command has been defined in the package.json file
      // Now provide the implementation of the command with  registerCommand
      // The commandId parameter must match the command field in package.json
      let disposable = vscode.commands.registerCommand('extension.ah01', function () {
        // The code you place here will be executed every time your command is executed
        //##############################################################################
        
				'Display a message box to the user'
				'#################################'
                                vscode.window.showInformationMessage('Hello all!');
        
				'Send DIR command to integrated terminal'
				'#######################################'
                                actTerm = vscode.window.activeTerminal;
                                if (actTerm != undefined) {
                                  vscode.window.activeTerminal.sendText("dir");
                                }
        
				'Set Message Bar'
				'###############'
                                 w = vscode.window;
                                 w.setStatusBarMessage("ok");

				'Swap Selection For "Swaped Data"'
				'################################'
                                actEd = w.activeTextEditor;
                                if (actEd != undefined) {
                                  actEd.edit(editBuilder => {
                                  // NB Only 1 or 2 works they dont work properly together....?
            
                                  //1
                                  editBuilder.replace (actEd.selection, "Swaped Data");
                                  console.log('Log Info');
                                  console.log(actEd.document.getText());
                                  console.log(actEd.selection);
                                  console.log(actEd.document.lineCount);
                                  console.log(actEd.document.lineAt(0).text);
                                  // 1
              
                                  /* //2 
                                  posAct = actEd.selection.active;                
                                  posAct._line = 1;
                                  posAct._character = 1;
                                  editBuilder.insert(posAct,"/* "+actEd.document.uri.fsPath+" *\/");
                                  */ //2
                                  })
                                }

				'Display a warning message box to the user'
				'#########################################'
                                w.showWarningMessage("OOPS");

				'Get Data From Input Box'
				'#######################'
                                 w.showInputBox({prompt:"Enter User Data",value:"Mr Somename",password:true}).then(function(value) {console.log(value);MyFunc(value);})

				'Open Save Dialog'
				'################'
                                 //x = w.showOpenDialog({properties:["openFile"]}).then(function(value){console.log(value);});
      }); // End of User Code

      context.subscriptions.push(disposable);
    }
    exports.activate = activate;

    'User Added Functions'
    '####################'
    function MyFunc(mytext) { vscode.window.showWarningMessage("Fron New Function "+ mytext);}
    function openDialog()   { vscode.window.showOpenDialog({properties:["openFile"]}).then(function(value){MyFunc(value);});}

    // this method is called when your extension is deactivated
    function deactivate() {}

    module.exports = {
      activate,
      deactivate
    }

## Adding More Commands


## in extention .js

add new 

    let disposable? = vscode.commands.registerCommand('extension.???', function () {
          ???;
     });

add new

    context.subscriptions.push(disposable?);


## in package.json

add new onCommand to activationEvents

    "activationEvents": [		
        "onCommand:extension.ah01",  
	"onCommand:extension.ah02",  
	"onCommand:extension.ah03"  

add new command

    "contributes": {  
      "commands": [  
         {  
           "command": "extension.ah01",  
           "title": "AH 01"  
         },  
         {  
           "command": "extension.ah02",   
           "title": "AH 02"  
         },  
         {  
           "command": "extension.ah03",  
           "title": "AH 03"  
         }  
    ]  