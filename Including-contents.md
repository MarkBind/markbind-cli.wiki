1. Use `<include>` tag to include another markdown or HTML document into current context.
  
  ```
    <include src="path/to/file" />
  ```
  
  Attributes:
  - `src`: specify the source file path. Use a hash (#) followed by the element id to include only a segment from the file.
    
    You could also use a remote address to load a remote accessible page/fragment (make sure they are CORS accessible). e.g.:
    ```
    <include src="https://rawgit.com/Gisonrg/MarkBindDeploy/book/index.html" />
    ```

  - `inline` (optional): make the included result an inline element. (wrapped in `<span>` tag)

  Examples:
  ```
    <include src="EstablishingRequirements.md#preview" inline/>
    <include src="../common/RequirementsVsSystemSpecification.md"/>
    <include src="../index.html" />
  ```

2. Wrap elements inside a `<div>` or `<seg> tag with an unique `id` if you wish to create a reusable content fragments inside a file (that could be included from other file).

  ```
     <seg id="segment1">
        Content of segment 1
     </seg>
     <div id="segment2">
        Content of segment 2
     </div>
  ```
  
  And use `include` tag to include it, specifying the segment (element) id with `#`.
  ```
    <include src="path/to/file#segment1"/>
  ```