Lambda parameters in the templating language now shadow template aliases and
enclosing alias parameters. Previously, defining `template-aliases.x = 'abc'`
caused `|x| x` to expand to `|x| 'abc'`, which could be a problem with
implicit 0-arg method keywords.
