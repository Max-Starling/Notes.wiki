# **JSON Web Token**

> **JSON Web Token (JWT)** is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with HMAC algorithm) or a public/private key pair using RSA.

**JWT** это открытый стандарт, который представляет собой компактный и автономный способ безопасной передачи информации между сторонами как JSON-объект. Эта информация может быть подтверждена и нажёжна, потому что
есть цифровая подпись. JWT можно подписывать используя секрет (HMAC алгоритм) или используя public/private пару ключей RSA.

### **Свойства JWT**   
- **Компатность (compact)**. Объясняется размером. Токен может быть выслан в query (запрос get), в body (запрос post) или же внутри headers.  
- **Автономность (self-contained)**. Payload содержит всю необходимую информацию о пользователе, чтобы избежать дополнительных запросов к БД.  

### **Когда нужен JWT**  
- **Аутентификация (authentication)**. Самый распространённый сценарий использования. Когда пользователь авторизировался, каждый последующий запрос содержит JWT, позволяющий пользователю пользователю получать доступ к роутам, сервисам и русурсам, который разрешены токеном.  
- **Обмен информацией (information exchange)**. JWT - хороший способ безопастной передачи информации между сторонами, потому что токены могут быть подписаны.  

### **Структура JWT**  
JWT имеет три части, разделённые точками **xxx.yyy.zzz**:  
- **Header**  
- **Payload**  
- **Signature**  

Header обычно состоит из двух частей:  
- **typ** - тип токена
- **alg** - хэширующий алгоритм

Затем этот код кодируется с помощью Base64Url, чтобы сформировать первую часть JWT.  

https://jwt.io/