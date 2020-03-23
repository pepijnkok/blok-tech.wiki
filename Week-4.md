# Onderzoek database
### MongoDB vs Mongoose
![databases](https://user-images.githubusercontent.com/59015908/77268675-fc362800-6ca6-11ea-9a42-f28e7fd36afc.png)

Ik heb gekeken naar de database MongoDB en de extensie Mongoose en hoe dit samenwerkt met Nodejs en waarom mensen met Nodejs vaak voor MongoDB kiezen.

MongoDB wordt veel samen gebruikt met Nodejs omdat een het een van de eerste wereldwijde bekende NoSQL solutie is.
Mongoose lijkt weer meer op een SQL doordat het gestructureerd is met schema's.

SQL databases are table based databases whereas NoSQL databases can be document based, key-value pairs, graph databases. SQL databases are vertically scalable while NoSQL databases are horizontally scalable. SQL databases have a predefined schema whereas NoSQL databases use dynamic schema for unstructured data.
Bron: https://www.guru99.com/sql-vs-nosql.html
 
MongoDB kan je op twee manieren gebruiken, lokaal of in de cloud, met MongoDB Atlas.

MongoDB is a general purpose, document-based, distributed database built for modern application developers and for the cloud era. No database makes you more productive.

Ik ben verder gaan kijken op de website onder het kopje learn en daarna What is MongoDB?.

Hier laten ze een tutorial zien van hoe MongoDB werkt en hoe je de code van de database kan implementeren in je eigen code. Ook had ik gekozen voor de MongoDB versie die lokaal draait en niet de Atlas versie. Hier heb ik voor gekozen omdat je voor de online versie altijd wifi nodig hebt en op het moment dat ik mijn database wil laten draaien en mijn wifi doet het niet, ik geen data kan ophalen.

De installatie van MongoDB heb ik aan de hand van een gebruiksaanwijzing van het vak backend development gedaan. Dit ging niet vlekkeloos. Bij mij kon ik al na een paar commands niet meer verder, mijn terminal herkende de command mongod niet. Dus ben ik verder op Google gaan kijken, verder was dit bij andere studenten namelijk wel gewoon gelukt.

Mongoose
Mongoose logo

Wat er op de Mongoose site zelf stond:

Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

Mongoose installeer je via een terminal met npm install mongoose Daarna zet je meerdere dingen in je eigen code.

Door Mongoose te gebruiken kan je makkelijker schemas maken en gebruiken. Mongoose heeft op dit moment 8 verschillende schema types.

Kleine recap
Dus MongoDB is een database die jou documenten in collections laat opslaan met een dynamische structuur. Mongoose is een JavaScript bibliotheek die helpt om schemas te definiëren met 'strongly typed data'. Met Mongoose kan je een Model creëren gebaseerd op een specifiek schema.

Mijn keuze
Na het installeren en gebruiken van MongoDB dacht ik dat het handig was om te kijken hoe Mongoose werkte, misschien vond ik dit wel fijner. Tijdens de download van Mongoose is het mij niet gelukt om deze te koppelen en hier dus mee te werken. Dit vond ik zelf jammer omdat ik al van klasgenoten had gehoord dat zij zelf Mongoose ook fijner vonden. Maar ik heb uiteindelijk ook goed met MongoDB kunnen werken en ik zie hier ook nog goed de ingevoerde gegevens terug, het duurt alleen wat langer voordat ik deze heb gevonden.

Bronnen: https://mongoosejs.com/docs/index.html https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527 https://www.mongodb.com


# Front-end development

### Looping

are used to repeatedly run a block of code - until a certain condition is met.
- For
- While
- do-while
- for in
-for of

while(x<5) 
(x<5) is de condition
for loop heeft een duidelijk einde
while loop doe dit totdat het vals is 



### Higher-Order Functions

 A Higher-Order function is a function that receives a function as an argument or returns the function as output.

Without Higher-Order function
```javascript
const arr1 = [1, 2, 3];
const arr2 = [];
for(let i = 0; i < arr1.length; i++) {
  arr2.push(arr1[i] * 2);
}
// prints [ 2, 4, 6 ]
console.log(arr2);
```

With Higher-order function map
```javascript
const arr1 = [1, 2, 3];
const arr2 = arr1.map(function(item) {
  return item * 2;
});
console.log(arr2);
```