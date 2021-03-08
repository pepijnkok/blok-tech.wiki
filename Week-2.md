# Job Story

### Job Story versie 1
Wanneer ik op reis ga wil ik graag vergezeld worden door een reispartner die dezelfde culturele interesses als ik heb, zodat ik naar mijn gewenste bestemming op reis kan gaan en deze ervaring samen met iemand kan delen.

#### Feedback
Ik heb mijn feedback aan medestudenten en leraren laten zien en feedback gevraagd. Hier kwam al snel uit dat mijn Job Story veelste lang was. Hierom heb ik mijn Job Story ingekort en duidelijker gemaakt tot het volgende:

### Job Story versie 2
Als ik een persoon aan het bekijken ben wil ik hun culturele interesses zien zodat ik deze kan liken of disliken.

# Project tech Schetsen
Matching met mensen scherm:
[[images/IMG_4147.PNG]]
Als alle mensen op zijn krijg je het volgende scherm:
[[images/IMG_4149.PNG]]

### Responsive website

![screencapture-file-Users-pepijn-Documents-CMD-Jaar-2-Blok-3-Project-Tech-website-index-html-2020-03-20-00_42_29](https://user-images.githubusercontent.com/59015908/77124692-db21cd00-6a43-11ea-8988-8142e1309f9f.png)

![screencapture-file-Users-pepijn-Documents-CMD-Jaar-2-Blok-3-Project-Tech-website-index-html-2020-03-20-00_42_55](https://user-images.githubusercontent.com/59015908/77124687-d65d1900-6a43-11ea-96c3-030e66d00538.png)

Ik was niet heel tevreden met dit idee dus ik heb mijn job story aangepast bij de feature van inloggen/registeren.

### Job Story versie 3
Wanneer ik op een andere device zit wil ik gemakkelijk kunnen inloggen

# Front-end Development
Huiswerk opdracht, dit stukje code zoekt alle tagName's in de code op en stopt ze in een Array.
```javascript
 function byTagName(node, tagName) {
   var nodes = [];
   
   checkTagName(node, tagName);
   
   return nodes;
   
   function checkTagName(node, tagName) {
    var nodeName = node.nodeName;
    var nodeNameLowerCase = nodeName.toLowerCase();
    var children = node.childNodes;
    
    if(nodeNameLowerCase === tagName) {
      nodes.push(node);
    }
    
    for(var index = 0; index < children.length; index++) {
      var child = children[index];
      
      checkTagName(child, tagName);
    }
  }
 }
```