## Что такое NodeJS

**Node.js** представляет **среду выполнения кода на JavaScript**, которая **построена на**  
**основе движка JavaScript Chrome V8**, который **позволяет транслировать вызовы на языке**  
**JavaScript в машинный код**.  

NodeJS прежде всего **предназначен для создания серверных приложений** на языке JavaScript. 

Инструмент **REPL (Read Eval Print Loop)** представляет **возможность запуска выражений на языке**  
**JavaScript в командной строке или терминале**.

В NodeJS **недоступны** такие базовые элементы языка JS как **DOM** и **объекты как window, document**.

## Модули

Node.js **использует модульную систему**.  
**Модуль** представляет **блок кода, который может использоваться повторно в других модулях**.

**Функция require("имя модуля / путь")** используется для **загрузки модулей**.

**Объект module.exports** - это то, что возвращает функция require() при получении модуля.

**Объект module** представляет **ссылку на текущий модуль**, а его свойство **module.exports**  
определяет экспортируемые свойства и методы модуля**.

**Также в module**:
- **module.filename** - полное (fully resolved) имя модуля
- **module.id** - уникальный идентификатор модуля, обычно совпадает с module.filename
- **module.loaded** - загружен ли модуль на данный момент
- **module.children** - модули, импортированные текущим модулем впервые
- **module.parent** - модуль, в котором импортирован текущий модуль
- **module.require(id)** - вызов require относительно модуля, на который указывает module

**Подключаемые модули кэшируются**, что **увеличивает производительность**, но может **привести**  
**к проблемам**:
```javascript
var greeting1 = require("./greeting.js");
console.log(`Hello ${greeting1.name}`); //Hello Alice

var greeting2 = require("./greeting.js");
greeting2.name= "Bob";

console.log(`Hello ${greeting2.name}`); //Hello Bob
// greeting1.name тоже изменилось
console.log(`Hello ${greeting1.name}`); //Hello Bob
```
## module.exports vs exports

**Переменная exports доступна в пределах области видимости модуля на уровне файла**.  
**Ей присваивается значение из module.exports** до оценки (evaluate) модуля.

Выглядит короче, но лучше не использовать, поскольку переменную exports  
можно изменить как и любую другую.  
В этом случае она больше не будет связана с module.exports.
```javascript
module.exports.hello = true; // будет экспортировано из модуля
exports = { hello: false };  // не будет экспортировано
```
**Запись в exports не меняет то, что будет экспортировано**.  

**Имитация require**:
```javascript
function require(/* ... */) {
  const module = { exports: {} };
  ((module, exports) => {
    function someFunc() {}
    exports = someFunc; // теряется связь с module.exports, модуль экспортирует {}
    module.exports = someFunc; // модуль экспортирует someFunc
  })(module, module.exports);
  return module.exports;
}
```

## Объект global и глобальные переменные

Node.js предоставляет **специальный объект global**, который **предоставляет доступ к**  
**глобальным (доступным из каждого модуля) переменным и функциям**.

```javascript
// в одном модуле
global.date = new Date();
val = 123;
// в другом модуле
console.log(global.val);
console.log(date);
```

Также в **каждом модуле доступны глобальные переменные __dirname и __filename**;  
**глобальные объекты console, module, process** и многие другие.

## Передача параметров приложению

**При запуске приложения** из терминала мы можем **передавать ему параметры**.  
**Для получения параметров** используется **массив process.argv**.
```javascript
// в терминале
node app.js starling
// в app.js
let nodePath = process.argv[0]; // путь к файлу node.exe, вызывающему приложение
let appPath = process.argv[1]; // путь к приложению
let name = process.argv[2]; // кастомный параметр, значение starling
```

## Асинхронность в NodeJS

**Асинхронность** представляет **возможность одновременно выполнять сразу несколько задач**.

Одним из способов организовать асинхронность кода является callback.  
**Функция callback принимает два параметра: информацию об ошибке и данные**.  
Это **общая модель функций обратного вызова**, которые передаются в асинхронные  
методы: **сперва ошибка, затем данные**.  
Этот принцип называется **"Error First"**.

Все колбеки в асинхронных функциях помещаются в специальную очередь, и начинают  
выполняться после того, как все остальные синхронные вызовы в приложении завершат  
свою работу.
```javascript
const displaySync = callback => ( callback() );

console.log("Начало работы программы"); // I
setTimeout(() => console.log("timeout 500"), 500); // V
setTimeout(() => console.log("timeout 100"), 100); // IV 
displaySync(() => console.log("without timeout")); // II
console.log("Завершение работы программы"); // III
```
## Работа с файлами

Для **работы с файлами** предназначен **модуль fs**.
```javascript
const fs = require("fs");
// синхронное чтение файла
const fileContent = fs.readFileSync("1.txt", "utf8");
// асинхронное чтение файла (не блокирует основной поток и выполняет cb в конце)
fs.readFile("1.txt", "utf8", (error,data) => { /*...*/ });
// синхронная запись в файл (перезапись файла)
fs.writeFileSync("1.txt", "Hi");
// асинхронная запись в файл (перезапись файла)
fs.writeFile("1.txt", "Hi", error => { /*...*/ });
// синхронное добавление записи в файл
fs.appendFileSync("1.txt", "Hi");
// асинхронное добавление записи в файл
fs.appendFile("1.txt", "Hi", error => { /*...*/ })
```
## I/O

I/O означает input/output.  
К I/O можно отнести чтение и запись в файлы, HTTP запросы, работа с БД и многое другое.

I/O занимает время и блокирует другие функции.

Чтобы провести одновременно две I/O операции, мы должны завести для каждой из них новый  
поток.
Но Javascript однопоточный (на самом деле - нет, но он имеет однопоточный event loop),
поэтому вторая операция будет дожидаться выполнения первой (блокироваться, Blocking I/O).

Cуществуют способы не дожидаться выполнения первой I/O операции (Non-blocking I/O).
Неблокирующая операция устраняет необходимость в мультипоточности, поскольку сервер  
может выполнять несколько запросов одновлеменно.

Consider a scenario where we request a backend database for the details of user1 and user2 and then print them on the screen/console. The response to this request takes time, but both of the user data requests can be carried out independently and at the same time.