# SEGTI – Entrenador Unidad III

Sitio estático autónomo, HTML/CSS/JavaScript en `index.html`. Contiene las 200 preguntas (100 selección múltiple y 100 completar) y su clave original, enlazadas por identificador. No requiere servidor, dependencias, API ni cuentas.

## Uso local
Extraer el ZIP y abrir `index.html` con Chrome, Edge o Firefox. El progreso se guarda localmente si el navegador lo permite.

## GitHub Pages
1. Abrir el repositorio `SebastianFuentesAvalos/practica_examen_iii_teorico`.
2. Subir los archivos contenidos en esta carpeta a la raíz de `main` (no subir la carpeta contenedora). Incluir `index.html`, `README.md` y, si es visible, `.nojekyll` (opcional para este sitio).
3. Ir a Settings → Pages → Build and deployment → Source: Deploy from a branch.
4. Elegir `main` y `/(root)`, pulsar Save.
5. Cuando Pages termine de desplegar, abrir `https://sebastianfuentesavalos.github.io/practica_examen_iii_teorico/`.

## Modos
- Reto 200: 30 segundos por pregunta, sin repetición, calificación final sobre 20.
- Misión 100%: 30 segundos por intento, errores y tiempos agotados al final de la cola; termina tras 200 aciertos únicos.
- Memoria activa: bloques de 20 tarjetas, respuesta oculta, autoevaluación, dos recuerdos consecutivos correctos por tarjeta. Las incorrectas vuelven después de hasta 3 tarjetas, las correctas después de hasta 7. Si quedan pocas, vuelven antes. Las tarjetas dominadas se programan para 1, 3, 7 o 14 días según su nivel; se priorizan las pendientes y las falladas. No es un examen objetivo y no utiliza reloj.

Las alternativas se mezclan en cada intento de los dos modos con reloj. Las respuestas de completar se comparan sin distinguir mayúsculas, tildes ni espacios externos; se conserva la puntuación técnica (por ejemplo, guiones y puntos). El reloj continúa si se sale al menú o se recarga la página. Las correcciones permanecen visibles hasta pulsar Siguiente. Las respuestas están en el código fuente: la aplicación es para práctica, no para supervisión de exámenes oficiales. Publicar solo si se tiene permiso para distribuir el material académico.

## Fundamento de aprendizaje
- Carpenter, Pan y Butler (2022), The science of effective learning with spacing and retrieval practice: https://www.nature.com/articles/s44159-022-00089-1
- MIT Open Learning, Spaced and interleaved practice: https://openlearning.mit.edu/mit-faculty/research-based-learning-findings/spaced-and-interleaved-practice
- Weinstein, Madan y Sumeracki (2018), Teaching the science of learning: https://doi.org/10.1186/s41235-017-0087-y
