I forbindelse med denne opgave blev der anvendt en række forskellige debugging-teknikker med det formål at identificere og rette fejl i koden. Processen omfattede blandt andet anvendelsen af breakpoints samt brugen af funktionerne Step Into, Step Over og Step Out til systematisk at navigere gennem koden og lokalisere det præcise sted, hvor fejlen opstod.

Efter fejlen var identificeret, blev den pågældende kodelinje testet ved hjælp af funktionen Evaluate. Denne funktion gør det muligt at eksekvere den samme kodestump flere gange samt afprøve ændringer uden at skulle foretage permanente ændringer i selve koden. Da et passende rettelsesforslag var fundet, blev koden opdateret i overensstemmelse hermed.

Efter rettelsen blev breakpointet fjernet, således at koden kunne testes uden afbrydelser. I den efterfølgende fase blev der anvendt et conditional breakpoint for at skabe et breakpoint under specifikke betingelser – i dette tilfælde, når hit count = 3. Koden blev herefter evalueret og justeret i overensstemmelse med resultaterne.

Alle anvendte breakpoints blev efterfølgende fjernet fra debugging-menuen for at sikre et ryddeligt arbejdsgrundlag. Som afsluttende trin blev der benyttet et exception breakpoint til at identificere den specifikke kodelinje, der forårsagede fejlmeddelelsen. Efter den endelige rettelse blev koden testet og fungerer nu efter hensigten.

Sammenfattende blev følgende debugging-teknikker anvendt i opgaven:
-Standard breakpoints
-Conditional breakpoints
-Exception breakpoints
-Kørsel af koden i debug mode med inspektion af variabler
-Analyse af programforløbet ved hjælp af stack-visning
-Navigation i koden ved brug af Step Into, Step Over og Step Out
-Evaluering af udtryk samt oprydning af breakpoints efter endt test

Disse metoder muliggjorde en effektiv fejlfinding og sikrede, at koden kunne valideres og optimeres på en systematisk og kontrolleret måde.