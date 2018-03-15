# tifnot
![](http://www.mynavblog.com/wp-content/uploads/2018/03/tifnot.png)

Allows to add statement: 

`IF not .. THEN BEGIN`

`..`

`END;`

# tifnotelse
![](http://www.mynavblog.com/wp-content/uploads/2018/03/tifnotelse.png)

Allows to add statement:

`IF not .. THEN BEGIN`

`..`

`END ELSE`

`..`

`END;`
# tifRecxRec
![](http://www.mynavblog.com/wp-content/uploads/2018/03/trecxrec.png)

Allows to add statement:

`IF Rec.Field <> xRec.Field THEN BEGIN`

`..`

`END;`

# tifRecxRecempty
![](http://www.mynavblog.com/wp-content/uploads/2018/03/trecxrecempty.png)

Allows to add statement:

`IF (Rec.Field <> xRec.Field) or (xRec.Field <> '') THEN BEGIN`

`..`

`END;`

# trepeatnext
![](http://www.mynavblog.com/wp-content/uploads/2018/03/trepeatnext.png)

Allows to add statement:

`Repeat`

`..`

`Until Record.Next = 0;`

# tnotisempty
![](http://www.mynavblog.com/wp-content/uploads/2018/03/tnotisempty.png)

Allows to add statement:

`IF not Rec.IsEmpty THEN BEGIN`

`..`

`END;`

# tnotisemptyelse
![](http://www.mynavblog.com/wp-content/uploads/2018/03/tnotisemptyelse.png)

Allows to add statement:

`IF not Rec.IsEmpty THEN BEGIN`

`..`

`END ELSE BEGIN;`

`..`

`END`