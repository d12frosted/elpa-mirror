C# extension for the eglot LSP client.  It starts csharp-ls
(https://github.com/razzmatazz/csharp-language-server) or Microsoft's
Roslyn language server, whichever `eglot-csharp-server' picks.  See the
README for its features and how to set it up.

Server settings go in `eglot-workspace-configuration', e.g.
`(:csharp (:analyzersEnabled t))' for csharp-ls.

The `csharp:/' URI handler is modeled after eglot-java's `jdt://' handler:
https://github.com/yveszoundi/eglot-java/blob/main/eglot-java.el
