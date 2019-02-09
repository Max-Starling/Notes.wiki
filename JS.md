### Приведение типов  
```javascript
{} + "" --> 0  
{} + [] --> 0  
{} + [] + "" --> 0  
{} + "" + [] --> 0  
[] + "" --> ""  
[] + {} --> "[object Object]"  
"" + [] --> ""  
"" + {} --> "[object Object]"  
"" + {} + [] --> "[object Object]"  
"" + [] + {} --> "[object Object]"  

1 && 3 --> 3  
1 && 3 && null --> null  
1 && 3 && null && undefined --> null
1 && 3 && null && undefined && 4 --> null
```
### Логические операторы
