# Common errors

## gulp serve malloc error (Unix Only)
`**************
gulp(975,0x104c15000) malloc: *** error for object 0x10164201c: pointer being freed was not allocated
*** set a breakpoint in malloc_error_break to debug
**************`

This is caused by missing sass files.
Be shure you've done a bower install bevore gulp serve.