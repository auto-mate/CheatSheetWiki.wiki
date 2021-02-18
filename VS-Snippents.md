Ctrl K+X Insert  
Ctrl K+B (add or find location)

## [Format](#format)  
## [CSharp](#csharp)  
[shellProgram](#shellProgram)  
[msgboxAction](#msgboxAction)  

## Format

    <?xml version="1.0" encoding="utf-8" ?>
    <CodeSnippets  xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
        <CodeSnippet Format="1.0.0">
            <Header>
                <Title>Square Root MS Example</Title>
                <Shortcut>sqrt</Shortcut>
                <Description>Code snippet Square Root</Description>
                <Author>MS</Author>
                <SnippetTypes>
                    <SnippetType>Expansion</SnippetType>
                </SnippetTypes>
            </Header>
              <Snippet>
                <Code Language="CSharp">
                  <![CDATA[double root = Math.Sqrt($Number$);]]>
                </Code>
                <Declarations>
                  <Literal>
                    <ID>Number</ID>
                    <ToolTip>Choose the number you want the square root of.</ToolTip>
                    <Default>16</Default>
                  </Literal>
                </Declarations>
          </Snippet>
        </CodeSnippet>
    </CodeSnippets>


## CSharp

### shellProgram  


    <?xml version="1.0" encoding="utf-8" ?>
    <CodeSnippets  xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
        <CodeSnippet Format="1.0.0">
            <Header>
                <Title>Run Shell Program</Title>
                <Shortcut>shellProgram</Shortcut>
                <Description>Code snippet Run Shell Program</Description>
                <Author>AH</Author>
                <SnippetTypes>
                    <SnippetType>Expansion</SnippetType>
                </SnippetTypes>
            </Header>
              <Snippet>
                <Code Language="CSharp">
                  <![CDATA[                  
                  System.Diagnostics.Process.Start("calc.exe");
                  ]]>
                </Code>
          </Snippet>
        </CodeSnippet>
    </CodeSnippets>


### msgboxAction

    <?xml version="1.0" encoding="utf-8" ?>
    <CodeSnippets  xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
        <CodeSnippet Format="1.0.0">
            <Header>
                <Title>Message Box Action</Title>
                <Shortcut>msgboxAction</Shortcut>
                <Description>Code snippet Message Box Action</Description>
                <Author>MS</Author>
                <SnippetTypes>
                    <SnippetType>Expansion</SnippetType>
                </SnippetTypes>
            </Header>
              <Snippet>
                <Code Language="CSharp">
                  <![CDATA[                  
                  // confirm something
                  DialogResult msg = MessageBox.Show("Prompt", "Header", MessageBoxButtons.OKCancel);
                  if (msg.ToString() == "OK") {
                  }                  
                  ]]>
                </Code>
          </Snippet>
        </CodeSnippet>
    </CodeSnippets>
