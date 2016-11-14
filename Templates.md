The templating system of Hashtopussy supports following inputs:

### Variables

Variables can be put into `[[.]]` brackets. It's also possible to call functions in there, for example:
`[[date([[val.getTime()]])]]`

### If

If statements can be made with/without else.

`{{IF [[value]] > 1}}Here Text which is displayed{{ELSE}}Or this text is displayed{{ENDIF}}`

### Foreach

To iterate over array you can use foreach.

`{{FOREACH var;[[arr]]}}Here [[var]]{{ENDFOREACH}}`

Additionally you can set a third parameter in the foreach loop which will contain a counter:

`{{FOREACH var;[[arr]];cnt}}Position [[cnt]]: Here [[var]]{{ENDFOREACH}}`

### For

`{{FOR x;[[start]];[[end]]}}Loop [[x]]{{ENDFOR}}`

or you can use constants too:


`{{FOR x;0;10}}Loop [[x]]{{ENDFOR}}`