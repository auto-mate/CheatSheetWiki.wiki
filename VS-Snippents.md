Ctrl K+X Insert  
Ctrl K+B (add or find location)

[Format](#format)  
[CSharp](#csharp)  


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


