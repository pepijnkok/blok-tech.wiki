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