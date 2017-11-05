# Renombrar multiples archivos
Para renombrar multiples archivos utilizando expresiones regulares se puede utilizar Windows PowerShell:

`dir The*04x.* | rename-item -NewName {$_.name -replace [Regex]::Escape("04x"),"s04e"}`

Se filtran los ficheros a renombrar con el comando `dir` y el texto a reemplazar y buscar está en la última parte