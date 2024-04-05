Para mejorar la gramática en el juego, hay que añadir nuevas etiquetas de objetos, títulos de personas, etc. en los archivos de texto ubicados en la carpeta Core/WordInfo/Gender en función del género de la palabra.

Este proceso se realiza casi automáticamente gracias al archivo de flujo de trabajo de GitHub [update-wordinfo.yml](https://github.com/Ludeon/RimWorld-Spanish/blob/master/.github/workflows/update-wordinfo.yml). Lo único que se debe hacer manualmente es mover las nuevas palabras (`Core/WordInfo/Gender/new_words.txt`) a `Female.txt`, `Male.txt`, `Neuter.txt` u `Other.txt`.

## Detalles:

Este workflow se activa cada vez que se pushea un commit a la rama master (o la indicada en el archivo). Cuando se activa, analiza los archivos XML ubicados en carpetas específicas en busca de elementos de etiqueta específicos. Para la lista actual de carpetas escaneadas, busca $rutas. Para la lista actual de elementos de etiquetas que se están analizando para obtener las palabras, busca .label. 
Las palabras nuevas se almacenan en `Core/WordInfo/Gender/new_words.txt` y deben ordenarse manualmente en `Female.txt`, `Male.txt`, `Neuter.txt` u `Other.txt`. Las palabras se convierten automáticamente a minúsculas y se ordenan alfabéticamente dentro de su lista.

Ten en cuenta que `Other.txt` no tiene ninguna función. Sirve más bien para almacenar palabras que no son ni femeninas, ni masculinas, ni neutras.