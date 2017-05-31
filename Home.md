Welcome to the gs-accessing-data-mysql wiki!

http://localhost:8080/libraryall/some?name=maliheh

**Att göra:**

- [x] 1. om man skickar in en användare som inte finns i databasen ; exempelvis 'Lisa' så får vi ett fel ..... 
förslag till lösning : det ska stå 'det finns ingen Lisa  i databasen' ...
- [x] 2. om 'maliheh' finns i databasen så ska man kunna hämta både http://localhost:8080/libraryall/some?name=maliheh och http://localhost:8080/libraryall/some?name=Maliheh .... 
förslag på lösning : börja metoden med att göra alla bokstäverna till 'gemener' (små bokstäver, stora bokstäver kallas för 'versaler').
- [ ] 3. det går att posta och skapa nya användare med 'curl'-verktyget ... vi ska skapa en websida (index.html) med två fält ...'name' och 'email' och kunna posta det till http://localhost:8080/libraryall/add (se projektet: 'https://github.com/spring-guides/gs-accessing-data-mysql'  för syntaxen -> curl 'localhost:8080/demo/add?name=First&email=someemail@someemailprovider.com' ) ... obs lite svårt ... vi måsta skapa ett web-projekt ... vi kan skapa ett nytta projekt .... som kör i wildfly ?
- [ ] 4. Man måste inte kunna pusha två user med samma namn i pogramet.Om 'maliheh' finns i databasen så man kan inte lägga en till!
