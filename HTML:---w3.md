Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

To activate the checker, set the following:
```vim
let g:syntastic_html_checkers = ['w3']
```

## Requirement:
This checker uses [curl][0].

## Checker options:
<dl>
<dt>g:syntastic_html_w3_api (string; default: 'http://validator.w3.org/check')</dt>
<dd>URL of the service to use for checking; leave it to the default to run the checks against <code>http://validator.w3.org/</code>, or set it to <code>http://localhost/w3c-validator/check</code> if you're running a local service</dd>
</dl>

## Note:

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_html_w3_<option>` variables.  The only exception is
`g:syntastic_html_w3_exec`, which can still be used to override `curl`'s
executable.

[0]: http://curl.haxx.se/
