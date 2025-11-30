## A. Patrón MVC

### i. Diagrama UML simple
*(Clases: Modelo, Vista, Controlador)*
<img width="1866" height="828" alt="DiagramaMVC2" src="https://github.com/user-attachments/assets/a27b29ba-2264-4a9a-8fb5-2f27cdaa349e" />
LINK: https://drive.google.com/file/d/1hKw_rSNyLsAhLGBOe8-yy3gB8qL2GhHz/view?usp=sharing


### ii. ¿Qué clase(s) pertenecen al Modelo?
Clases que representan entidades puras del juego. Su responsabilidad es la de representar las entidades reales en el código. Son usadas por todos los demás componentes y no dependen de otra capa externa:
* `Sala`
* `Ficha`
* `EstadoFicha`
* `Jugador`
* `EstadoSala`
* `ColorJugador`
* `ServicioJuego`: Esta clase es mas bien un intermediario, contiene la logica de negocios concentrada. Utiliza las otras entidades

### iii. ¿Qué clase(s) pertenecen a la Vista?
Clases que son, en su mayoría, JForms; representan lo visual del sistema. Su responsabilidad y propósito es la de interactuar de primera mano con el usuario, mostrarle los movimientos e interpretar lo devuelto por el controller:
* `Sala`
* `GameEvents (Interfaz de eventos)`
* `Juego`
* `RegistroJF`

### iv. ¿Qué clase(s) pertenecen al Controlador?
Esta única clase orquesta, recibe y envía los movimientos y acciones hechas por el cliente. Utiliza otros componentes para ello, tales como el servicio:
* `Controlador`

### v. Justificación: ¿Cómo ayuda MVC a mantener bajo acoplamiento?
Ayuda debido a que permite separar las responsabilidades en el diseño y arquitectura del juego.
* **Tamaño y Complejidad:** Ayuda a mantener los componentes pequeños y con una complejidad moderada.
* **Modularidad:** Cada capa mantiene su propia autonomía y no depende de las otras en su totalidad para su desarrollo.

---

## B. Patrón Dispatcher

### i. Diagrama de secuencia o flujo

<img width="2422" height="2430" alt="DiagramaFlujoDispatcher" src="https://github.com/user-attachments/assets/8299d94a-f7d2-4d39-b218-9ed86598781a" />
LINK: https://drive.google.com/file/d/1KqPihz-cAT9jHfiU4xIhmMx-HDvgU_a4/view?usp=sharing


### ii. Descripción del componente Dispatcher
El Dispatcher en nuestro sistema está enfocado e implementado dentro de la arquitectura **Pipes and Filters**.
* **Función Principal:** Conducir la petición al filtro al que le corresponde.
* **Responsabilidad:** El filtro es quien ejecuta la acción, pero el Dispatcher es quien identifica el tipo de mensaje y lo manda a donde debe ir.
* **Enfoque:** Este diseño fue el seleccionado como el más adecuado para nuestra arquitectura actual.

### iii. Ejemplo de uso: "Cuando un jugador hace clic en Lanzar Dado..."
1.  Cuando el jugador hace clic en "Lanzar dado", la petición llega a la **Pipeline**.
2.  A través del `ctx` (que contiene la Petición/Mensaje), el Dispatcher identifica el tipo de acción.
3.  Tras esto, se invoca al filtro específico (`TirarDadoFilter`).
4.  El filtro utiliza el servicio para lanzar el dado y finalmente devuelve su resultado.

### iv. Beneficios: En términos de Centralización, Seguridad y Trazabilidad
* **Desacoplamiento:** El Dispatcher evita acoplar dependencias directas entre los Filters.
* **Lógica Simplificada:** No se carga lógica extra a los controladores u otros componentes; el Dispatcher sabe a quién mandar el mensaje, eliminando la necesidad de que otros componentes conozcan este flujo.
* **Modularidad:** El Dispatcher cumple su único propósito sin comprometer a los demás componentes.
* **Logging y Trazabilidad:** Permite escribir las acciones de forma sencilla. Al usar una tubería (pipeline), se pueden interceptar los mensajes antes de ser procesados para registrarlos (logging).