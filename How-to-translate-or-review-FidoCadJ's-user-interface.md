Translating the FidoCadJ user interface is quite easy!

All is contained in some resource files which are dynamically loaded by
FidoCadJ whenever a message is be shown. Those files are called
MessagesBundle_aa_BB.properties and are contained in the bin directory
of FidoCadJ master branch:

https://github.com/DarwinNE/FidoCadJ/tree/master/bin

They are also packed in the bin directory of the fidocadj.jar archive. In the file name, 
the letters aa stand for the user language code and BB
for the country code corresponding to the locale of the translation. For
example, the file MessagesBundle_en_US.properties contains the English version
for the United States locale.

If you want to translate FidoCadJ in your language, you may first determine
your locale (the code for the language and the name of your country) and copy
the file MessagesBundle_en_US.properties with the aa and BB fields
corresponding to your locale. For example, the Italian version is called
MessagesBundle_it_IT.properties. Then you may open the file with your favorite
text editor (no formatting at all! Microsoft Word will not do) and you will
find something like what follows:

``````
File = File
New = New
Open = Open file
Save = Save
SaveName = Save as...
Export = Export
Print = Print
Close = Close
Edit_menu = Edit
Undo = Undo
Redo = Redo
Cut = Cut
Copy = Copy
Paste = Paste
SelectAll = Select All
Rotate = Rotate
Mirror_E = Mirror
...
``````

Each line is composed by a key and the corresponding string which you may
translate. Do not touch the key at the beginning of the line. Here is for
comparison the translated Italian version:

``````
File = File
New = Nuovo disegno
Open = Apri un file
Save = Salva
SaveName = Salva con nome
Export = Esporta
Print = Stampa
Close = Chiudi
Edit_menu = Composizione
Undo = Cancella
Redo = Ripristina
Cut = Taglia
Copy = Copia
Paste = Incolla
SelectAll = Seleziona tutto
Rotate = Ruota elemento
Mirror_E = Specchia elemento
...
``````
Be careful that sometimes at the end of the messages there are spaces,
useful for the correct formatting. You may put them also in the new version of
the file.

When you have finished the translation, you may copy the file with the correct
name in the bin directory of FidoCadJ and run FidoCadJ from sources. If the application 
recognizes that a language resource file corresponding to the operating system local is present,
it just load it. If it is missing, the English version is loaded.
If you want to test your work, you can employ the -l option when launching the 
program by the command line.

If you prepare a translation of the FidoCadJ user interface in your language,
please keep us informed. We will review it and include in the next version of
FidoCadJ!