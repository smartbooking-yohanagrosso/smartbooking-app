## Proyecto Aplicación Móvil | Tecnicatura Superior en Desarrollo Web y Aplicaciones Digitales | ISPC


# smartbooking-app
Aplicación móvil nativa para Android

Proyecto mesas finales en la **Tecnicatura Superior en Desarrollo Web y Aplicaciones Digitales – ISPC**.

Creado por  **Yohana Eugenia Grosso**   | Dev / Tester / Analista de Ciberseguridad   

## Descripción de qué hace y para quién

**Smartbooking-app** es App Android para el coworking de SmartBooking Solutions, que tiene una sola sala. 
El **usuario** se registra, ve y edita su perfil y además puede crear, consultar, modificar y cancelar sus reservas.
El **administrador** gestiona usuario y todas las reservas.

## Qué comparte con el sistema web
La app no guarda las reservas por su cuenta: las pide y las envía a una API REST. Esa API guarda todo en la base de datos MySQL.
La web (o Django Admin) usa la misma base, así que los cambios se ven en los dos lados.

## Tecnologías

App: Java, Android Studio, Retrofit y Gson.
Backend: Django REST Framework y MySQL.
Testing: JUnit, MockWebServer, Espresso, Postman y Newman.
Seguridad: JWT, roles y permisos, HTTPS y almacenamiento cifrado del token
