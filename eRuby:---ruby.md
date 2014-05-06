Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

This checker will use your default `ruby` command, so in case that's not
the version you want you can override it as follows (example for 1.9 on
Debian-based systems):
```vim
let g:syntastic_ruby_exec = 'ruby1.9.1'
```

## Note:

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_eruby_ruby_<option>` variables.  The only exception
is `g:syntastic_eruby_ruby_exec`, as noted above.
