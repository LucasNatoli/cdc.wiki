## Lista de endpoints

API Publica

|URL | method | lalala |
|----|--------|-------|
|/checkpoint|GET|Verifica si la aplicación esta viva y si la sesión esta activa.|
|/accounts/login|POST|Intenta validar un par Dni, Clave para verificar una cuenta. Si tiene éxito responde con la informacion basica del usuario. Si falla devuelve distintos códigos http para ser procesador por el cliente.|
|/accounts/register|POST|Intenta registrar una nueva cuenta en el sistema. Si tiene exito responde con una redireccion a la url de verificacion de cuenta (mediante pin enviado por sms). Si falla devuelve distintos códigos http para ser procesados por el cliente.|
