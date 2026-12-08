# 🃏 Juego de Memoria (Memotest Web)

Un juego clásico de memoria construido con HTML, CSS y JavaScript puro, diseñado para jugarse tanto en computadora como en dispositivos móviles desde el navegador.

🔗 **Jugar online:** [https://nozomiprojects.github.io/juego-memoria/](https://nozomiprojects.github.io/juego-memoria/) *(verificá que coincida con el nombre exacto de tu repositorio)*

---

## 📜 Reglas del juego

1. **Tablero:** La partida comienza con **16 cartas boca abajo** dispuestas en una cuadrícula de **4 × 4** (8 pares de imágenes mezcladas al azar).
2. **Turnos:** En cada jugada debés hacer clic o tocar **dos cartas** para revelar su imagen:
   * **Si coinciden:** El par se retira de la cuadrícula, se apila en el apartado inferior de *"Pares encontrados"* y sumás **+10 puntos**.
   * **Si no coinciden:** Las cartas vuelven a darse vuelta boca abajo y se descuenta **-1 punto** de tu marcador.
3. **Puntaje:** El marcador inicia en `0` y **puede volverse negativo** si acumulás varios fallos seguidos.
4. **Objetivo:** Encontrar los **8 pares** en la menor cantidad de errores posible para lograr el puntaje máximo (`80 puntos`). Al finalizar o en cualquier momento podés presionar **↻ Reiniciar** para mezclar nuevamente el tablero.

---

## 🛠️ Personalización de imágenes

Para cambiar las cartas por tus propias fotos o ilustraciones, solo tenés que reemplazar los archivos dentro de la carpeta `img/` manteniendo sus nombres (o editar las rutas en `index.html`):

* `img/dorso.png`: Imagen trasera compartida por todas las cartas.
* `img/carta1.png` a `img/carta8.png`: Las 8 imágenes únicas que forman los pares.