You can configure straight to build tree-sitter-module as an Emacs package with support for automatically compiling the tree-sitter grammars:

```lisp
(use-package tree-sitter-module
  :straight (tree-sitter-module
             :type git :host github
             :repo "casouri/tree-sitter-module"
             :pre-build (("./batch.sh"))
             :files ("dist/*.so" "dist/*.dll" "dist/*.dylib"))
  :init
  ;; Search for tree-sitter modules in this packages build directory.
  (with-eval-after-load 'treesit
    (add-to-list 'treesit-extra-load-path
                 (straight--build-dir "tree-sitter-module"))))
```