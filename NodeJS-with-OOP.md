## NodeJS with OOP example
* Tạo file **book.js**
```
class Book {
    constructor(name, author) {
        this.name = name;
        this.author = author;
    }

    getName() {
        return this.name;
    }

    setName(name) {
        this.name = name;
    }

    getAuthor() {
        return this.author;
    }

    setAuthor(author) {
        this.author = author;
    }
}

module.exports = Book;
```
* Tạo file **index.js**
```
var Book = require('./book');
console.log('NodeJS with OOP');

var book = new Book('Javascript with OOP', 'hainv');
console.log('data: ', book.getAuthor());
```
* Run code
```
$ npm start
```