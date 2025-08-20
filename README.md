¡Tu Conversor de Monedas Personal! 💵💱💶
¡Hola! Este es mi proyecto de Conversor de Monedas, que creé como parte del emocionante Challenge de Alura Latam y Oracle ONE. ¡Fue un viaje genial para aprender sobre el desarrollo Back-End!

¿Qué hace este conversor? 📝
Imagina que necesitas saber cuánto son 100 dólares en euros, ¡al instante! Este programa, hecho en Java, te ayuda con eso. Se conecta a una API (como un servicio en línea) que le da las tasas de cambio más recientes. Así, puede tomar esa información, entenderla (porque viene en un formato especial llamado JSON), encontrar las monedas que te interesan y mostrarte el resultado de una forma súper clara.

Pero eso no es todo. ¡También lleva un registro! Cada vez que haces una conversión, la guarda con la fecha y la hora exactas. Así, si quieres recordar cuánto valía el dólar la semana pasada, puedes revisar tu historial. ¡Es como tu diario de conversiones!

¿Con qué está hecho? 💻
Para que todo esto funcione, usé algunas herramientas clave:

Java: Es el lenguaje de programación principal, el "cerebro" detrás de todo.
Una API de tasas de cambio: Es el "chismoso" que nos dice cuánto vale cada moneda en tiempo real.
Gson: Esta es una biblioteca que ayuda a mi programa a entender el "idioma" JSON en el que la API le da la información.
Git/GitHub: Esto es como un "control de versiones" para mi código. Me ayuda a mantener todo organizado y a colaborar si estuviera trabajando en equipo.
IntelliJ IDEA: Mi "taller" de programación, donde escribí, probé y arreglé todo el código.
¿Cómo está organizado el código? 🧩
El proyecto tiene varias partes, cada una con su trabajo específico:

Calculos.java: Aquí es donde ocurre la magia de las matemáticas. Se encarga de hacer las conversiones, guardar los valores y preparar los mensajes que ves.
ConsultaConversion.java: Este es el "mensajero" que va y viene de la API para traer las tasas de cambio.
GeneradorDeArchivos.java: El "secretario" que se asegura de que tu historial de conversiones quede bien guardado en un archivo de texto.
Principal.java: Este es el "director de orquesta". Es lo primero que se ejecuta y se encarga de hablar contigo por la consola, mostrarte el menú y gestionar todo el proceso de conversión.


¿Cómo lo usas? 🚀
¡Es muy fácil!

Primero, "descarga" este proyecto a tu computadora (clonando el repositorio).
Luego, ábrelo en IntelliJ IDEA (o tu programa favorito para Java).
Busca la clase Principal.java y ¡ejecútala!
A partir de ahí, solo tienes que seguir las instrucciones que aparecen en tu pantalla para empezar a convertir monedas.