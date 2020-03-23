# Onderzoek database
### MongoDB vs Mongoose
![databases](https://user-images.githubusercontent.com/59015908/77268675-fc362800-6ca6-11ea-9a42-f28e7fd36afc.png)

Ik heb gekeken naar de database MongoDB en de extensie Mongoose en hoe dit samenwerkt met Nodejs en waarom mensen met Nodejs vaak voor MongoDB kiezen.

MongoDB wordt veel samen gebruikt met Nodejs omdat een het een van de eerste wereldwijde bekende NoSQL solutie is.
Mongoose lijkt weer meer op een SQL doordat het gestructureerd is met schema's.

SQL databases are table based databases whereas NoSQL databases can be document based, key-value pairs, graph databases. SQL databases are vertically scalable while NoSQL databases are horizontally scalable. SQL databases have a predefined schema whereas NoSQL databases use dynamic schema for unstructured data.

## MongoDB 
MongoDB is a general purpose, document-based, distributed database built for modern application developers and for the cloud era. No database makes you more productive.

MongoDB kan je op twee manieren gebruiken, lokaal of in de cloud, met MongoDB Atlas.

Hier wordt laten zien hoe MongoDB werkt en hoe je de code van de database kan implementeren in je eigen code. Ook heb ik gekozen voor de MongoDB versie die lokaal op mijn laptop draait en niet de Atlas versie. Dit vind ik zelf handiger omdat ik al mijn schoolwerk op mijn laptop doe en niet overal altijd internet op mijn laptop heb.
Hierdoor kan ik mijn database aan laten staan en nog steeds data kunnen ophalen.

De installatie van MongoDB heb ik zelf gevolgd door de stappen van de backend repository op Github te volgen. Na de installatie herkende MongoDB de commands: 'mongo' en 'mongod' niet terwijl er in de stappen stond dat ik deze nu moest gebruiken. Ik heb de leraar gevraagd wat er hier mis ging en hij raadde mij aan om MongoDB lokaal te installeren. Ik heb MongoDB community gedownload met mongo homebrew omdat een klasgenoot van mij dit aanraadde omdat dit voor haar een werkende oplossing was.

## Mongoose
Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

Mongoose installeer je via een terminal met npm install mongoose Daarna zet je meerdere dingen in je eigen code.

Door Mongoose te gebruiken kan je makkelijker schemas maken en gebruiken. Mongoose heeft op dit moment 8 verschillende schema types.

Kleine recap
Dus MongoDB is een database die jou documenten in collections laat opslaan met een dynamische structuur. Mongoose is een JavaScript bibliotheek die helpt om schemas te definiëren met 'strongly typed data'. Met Mongoose kan je een Model creëren gebaseerd op een specifiek schema.

Mijn keuze
Na het installeren en gebruiken van MongoDB dacht ik dat het handig was om te kijken hoe Mongoose werkte, misschien vond ik dit wel fijner. Tijdens de download van Mongoose is het mij niet gelukt om deze te koppelen en hier dus mee te werken. Dit vond ik zelf jammer omdat ik al van klasgenoten had gehoord dat zij zelf Mongoose ook fijner vonden. Maar ik heb uiteindelijk ook goed met MongoDB kunnen werken en ik zie hier ook nog goed de ingevoerde gegevens terug, het duurt alleen wat langer voordat ik deze heb gevonden.

Bronnen: https://mongoosejs.com/docs/index.html https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527 https://www.mongodb.com https://www.guru99.com/sql-vs-nosql.html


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