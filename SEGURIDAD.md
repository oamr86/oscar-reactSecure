# Seguridad

## Repositorio

<https://github.com/oamr86/oscar-reactSecure.git>

## Almacenamiento de credenciales

En el navegador se almacenan las cookies `boveda_access` y `boveda_refresh`, las cuales contienen los tokens de autenticación generados para la sesión del usuario.

Es fundamental que estas cookies se configuren con el atributo `HttpOnly`, ya que esto impide que puedan ser accedidas o modificadas mediante scripts ejecutados en el navegador, reduciendo así el riesgo de ataques como Cross-Site Scripting (XSS).

## Validación de sesión

El proceso de validación de sesión se realiza de la siguiente manera:

1. Se verifica la existencia de la cookie correspondiente.
2. Se extrae el token almacenado en la cookie y se valida su autenticidad e integridad.
3. Si el token es válido, se obtiene el `sessionID` asociado.
4. Se comprueba que la sesión vinculada a dicho `sessionID` exista y se encuentre activa.
5. Si todas las validaciones son satisfactorias, la sesión se considera válida.

## Refresh Tokens

Cuando un refresh token es comprometido y no existe un mecanismo de rotación, un tercero podría utilizarlo para suplantar la identidad del usuario mientras el token permanezca vigente y la sesión no haya sido cerrada.

Por el contrario, si se implementa la rotación de refresh tokens, cada token solo puede utilizarse una única vez para obtener uno nuevo. En este escenario, aunque un token sea filtrado, dejará de ser válido después de su primer uso, reduciendo significativamente el riesgo de uso indebido.