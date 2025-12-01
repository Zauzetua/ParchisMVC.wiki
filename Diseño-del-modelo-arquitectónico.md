## a. Diagrama de clases UML

<img width="1078" height="911" alt="DiagramaClasesDominioJesus" src="https://github.com/user-attachments/assets/5556751c-ed17-4759-ab9f-2840fc054b4a" />

## b. Atributos y métodos clave de cada clase

**Partida**
* **Responsabilidad:** Orquesta el flujo del juego (Game Loop).
* **Métodos clave:**
  * `iniciarJuego()`: Encargado del setup inicial.
  * `procesarMovimiento()`: Ejecuta la lógica central de los turnos.

**Sala**
* **Responsabilidad:** Contenedor principal del estado del dominio.
* **Atributos clave:**
  * Listas de `jugadores` y mapa de `fichas`.
  * `indiceTurno` actual.
  * Estado general (`ESPERANDO`, `JUGANDO`).

**Jugador**
* **Responsabilidad:** Representa al usuario dentro de la sesión.
* **Atributos clave:** `id`, `nombre`, `color` asignado y bandera `listo`.

**Ficha**
* **Responsabilidad:** La entidad móvil sobre el tablero.
* **Atributos clave:**
  * `posicion` (entero 0-68).
  * `estado` (BASE, TABLERO, CASA).
  * Referencia al `dueñoId`.

**Tablero**
* **Responsabilidad:** Servicio que encapsula las reglas físicas y matemáticas del espacio de juego.
* **Métodos clave:**
  * `calcularPosicion()`: Calcula la coordenada destino según el valor del dado.
  * `validarMovimiento()`: Verifica reglas de legalidad del movimiento.

**DadoAleatorio**
* **Responsabilidad:** Generador de entropía (números enteros).

---

## c. Relaciones entre clases

* **Sala — Jugador (Composición):** Relación fuerte. Una `Sala` contiene de 2 a 4 jugadores. El ciclo de vida de los objetos `Jugador` está ligado a la existencia de la `Sala`.
* **Sala — Ficha (Composición):** Relación fuerte. La `Sala` gestiona la existencia de 8 a 16 fichas (dependiendo de la cantidad de participantes).
* **Partida -> Sala (Asociación):** La `Partida` administra y modifica el estado contenido en la `Sala`.
* **Ficha -> Jugador (Asociación):** Relación conceptual *many-to-one* donde cada `Ficha` conoce la identidad de su propietario (`dueñoId`).

---

## d. Reglas de negocio implementadas

* **Salida de base:** Una ficha solo puede transicionar al estado *EN_TABLERO* si el dado arroja un valor de 5.
* **Bonificación por turno:** Si el jugador obtiene un 6, se le otorga un turno extra.
* **Bloqueos:** Gestión de casillas ocupadas que impiden el paso (barreras).
* **Inmutabilidad en meta:** Las fichas que han alcanzado el estado *CASA* o meta ya no pueden realizar movimientos.
* **Captura de piezas:** Lógica para "comer" fichas oponentes y regresarlas a *BASE*.
* **Condición de término:** Determinación de victoria y derrota al completar el recorrido.
* **Casillas seguras:** Hay posiciones donde no se pueden comer a otras fichas, estas son casillas seguras.

**La mayoria de estas reglas de negocio son hechas y validadas en el Servicio, estas clases son entidades. Es el servicio quien se encarga de llevarlas a cabo.**