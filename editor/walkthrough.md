## Locate the first actionable source-style violation

Returns [clean, indentation violations, overlong rows, first problem row]. Supply aligned nonblank physical lines and their display widths. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `towhee-demo.blyx`.
2. Type `blyx-towhee-demo` and select **Towhee — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
0
1
1
1
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-towhee)
