### Kodestandard 
Følgende er en oversigt over Semesterprojektets kodestandarder. Formålet med kodestandarden er, at sikre overensstemmelse mellem Gruppe 20's medlemmer omkring hvad der er god og dårlig kodeskik. Ved overensstemmelse vil gruppe opnå højere kodekvalitet og kunne arbejde mere effektivt sammen.
Dettes opnåes ved:
* Organized
* Easy to read
* Easy to understand
* Maintainable
* Efficient
* Completeness
* Correctness
* KISS (Keep-it-simple-stupid)

## Naming
* Tydelig og ikke-forkortet navngivning af metoder og variabler

### Variable cases
![Name casing](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/name-casing.png)

### Variable naming
Et variable navn skal beskrive variablens formål. Hvis der tilføjes ekstra information såsom type i variable, er det et tegn for et dårligt variable navn.<br/>
![Variable naming](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/variable-naming.png)

### Class attribute naming
Følger de samme regler for variabler<br/>
![Class attribute naming](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/class-attribute-naming.png)

### Include units in variable names
Der skal inkluderes units i variable names, så det gør forståelsen for forskellen mellem variabler og læsbarheden høj.<br/>
![Units in variable names](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/units-in-variable-names.png)

## Space pad operators and equals
Der skal være klar visuel separation af operationer, så det giver en bedre læsbarhed.<br/>
![Space pad operators](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/space-pad-operators.png)

## Indent style
Vi gør brug af "one true brace style" aka 1TBS. Dvs. at 1TBS har sin åbne brace på starten af linjen. <br/>
![Indent style](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/indent-style.png)

## Kommentarer
Vi skriver kommentar til de metoder vi mener er komplekse, dvs. kode som vi ikke vil forstå i morgen, om 1 uge, eller om 1 år. Det vil ikke sige getters og setters i en klasse.<br/>
![Comments](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/comments.png)

## Metoder
* Skal være selvforklarende
* Skal være så simple/korte som muligt
* Ikke være mere end 10 linjer
* Den må heller ikke gå udover midterskærmen i Netbeans

**Nogle gange kan prefixes give mening**:
* Is/Has/Can - to ask a question about something and return bool type
* Set/Get - to set/get a value
* Initialize - to initialize an object
* Compute - to compute something 

### Returns
Der skal altid returnes tidligt i koden, hvis nødvendigt. Der mp ikke returnes midt i en kode block.

## Ternary operator
Der sættes altid parentes omkring expressionen i en ternary operator.
![ternary operator](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/ternary-operator.png?raw=true)

## Kode reviews
Der laves pair reviews på alt kode, derfor laver vu pull requests, som har minum krav at en anden skal tjekke og godkende koden i github, før den kan blive merged ind i master branchen.

## Branching
Alt koden der ligger i master, skal være deployable. Derfor tester hver udvikler deres kode før de merger den til master og tjekkes i kode review.

## Implementerings praksisser
Vi gør brug af defensive programming, hvor vi laver tjek af conditions før der gøres brug af dem.
![Defensive programming](https://github.com/Sigurjon90/SemesterProjekt-Semester2/blob/master/pictures/code-standard/defensive-programming.png)

## Linter
Vi vil forsøge at implementere en linter/code analyser i Netbeans for at overholde vores kode standarder.
