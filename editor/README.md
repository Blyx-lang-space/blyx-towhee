# Blyx Towhee

Combine indentation and line-width diagnostics for a measured source file.

This extension includes the Blyx Towhee 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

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

## Use Towhee in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/towhee`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-towhee-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-towhee-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/towhee) · [Framework source](https://github.com/Rahulchaube1/blyx-towhee/tree/9b4c90ce714e110b211fc57a31d52f3cfdd2b8e2) · [Report an issue](https://github.com/Rahulchaube1/blyx-towhee/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
