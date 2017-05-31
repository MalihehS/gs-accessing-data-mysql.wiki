Welcome to the gs-accessing-data-mysql wiki!

http://localhost:8080/libraryall/some?name=maliheh

**Att göra:**

- [x] 1. om man skickar in en användare som inte finns i databasen ; exempelvis 'Lisa' så får vi ett fel ..... 
förslag till lösning : det ska stå 'det finns ingen Lisa  i databasen' ...
- [x] 2. om 'maliheh' finns i databasen så ska man kunna hämta både http://localhost:8080/libraryall/some?name=maliheh och http://localhost:8080/libraryall/some?name=Maliheh .... 
förslag på lösning : börja metoden med att göra alla bokstäverna till 'gemener' (små bokstäver, stora bokstäver kallas för 'versaler').
- [x] 3. det går att posta och skapa nya användare med 'curl'-verktyget ... vi ska skapa en websida (index.html, i ett annat projekt) med två fält ...'name' och 'email' och kunna posta det till http://localhost:8080/libraryall/add (se projektet: 'https://github.com/spring-guides/gs-accessing-data-mysql'  syntaxen -> curl 'localhost:8080/demo/add?name=First&email=someemail@someemailprovider.com' (princip : key=value&key=value) ) ... obs lite svårt ... vi måsta skapa ett web-projekt ...
- [x] 4. Man får inte skapa två användare med samma namn. Om 'maliheh' finns i databasen så får man  inte lägga till henne igen!
- [ ] 5. senare (med hjälp av _Ingimar_) utveckla punkt 3, ha allt i samma projekt!
- [x] 6. Man får inte skapa en användare med tom email-adress!
- [ ] 7. Refaktorering av kod : man får inte använda System.out.println utan man ska använda sig av en Logger ... ( exempelvis Log4j , se kanbanflow ) eller provar att använda projektet lombok ( men bara @log-funktionaliteten) 
