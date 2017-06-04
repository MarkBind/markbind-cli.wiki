1. Use `<include>` tag to include another markdown or HTML document into current context.
  
  ```
    <include src="path/to/file" />
  ```
  
  Attributes:
  - `src`: specify the source file path. Use a hash (#) followed by the segment id to include only a segment from the file.
  - `inline` (optional): make the included result an inline element. (wrapped in `<span>` tag)

  Examples:
  ```
    <include src="EstablishingRequirements.md#preview" inline/>
    <include src="../common/RequirementsVsSystemSpecification.md"/>
    <include src="../index.html" />
  ```

2. Use `<segment>` if you wish to create a reusable content fragments inside a file (that could be included from other file). Or, create any element with an `id` attribute would also work.

  ```
     <seg id="segment1">
        Content of segment 1
     </seg>
  ```
  
  And use `include` tag to include it, specifying the segment (element) id with `#`.
  ```
    <include src="path/to/file#segment1"/>
  ```