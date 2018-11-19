La idea es crear una aplicación de juego de mesas, que pueda ser capaz de soportar un juego como bang.

# Términos utilizados en el proyecto
* Jugador: Usuario que podrá participar del juego
* Observador: Usuario que podrá ver a todos los jugadores y hacer seguimiento de una o mas partida
* Mesa: Lugar en la Interfaz de usuario que todos los jugadores y observadores pueden ver
* Espacio: Un espacio en la Interfaz de usuario donde se puedan dibujar las cartas de un jugador o la mesa

# Requerimientos
* Varios jugadores deben conectarse a la aplicación
* Varios observadores deben conectarse a la aplicación
* El estado del juego debe sincronizarse entre todos los jugadores conectados y los observadores, de forma que todos vean el mismo juego sin importar problemas como perdida de paquetes o request de datos. (Se recomienda usar un histórico de movidas compartido por todos)
* La UI debe brindar una vista de la mesa con las siguientes caracteristicas:
  * La mesa debe contar con un espacio para las cartas de acciones boca abajo.
  * Debe tener un espacio para las cartas ya jugadas boca arriba.
  * La mesa debe mostrar los espacios de los jugadores en sentido horario (configurable)
* La UI debe brindar las siguientes características al jugador:
  * Una mano que solo él y los observadores puedan ver
  * Un espacio en mesa para su personaje
  * Un espacio en mesa para ver sus puntos de vida (balas)
  * Un espacio en mesa para sus cartas de equipamiento
  * Un espacio en mesa para las cartas jugadas en su turno
  * Debe poder mover una carta desde cualquier espacio hacia otro dentro de la mesa, o de las manos de otros jugadores. (El motor de reglas de juego podrá habilitar o deshabilitar esta acción)
  * Debe poder cambiar sus puntos de vida o de otros jugadores. (El motor de reglas de juego podrá habilitar o deshabilitar esta acción)
* La UI debe brindar las siguientes características al observador: 
  * Por defecto podrá ver la mesa que todos los jugadores ven
  * Tendrá una opción por la cual podrá tener la misma vista que un jugador que seleccione pero no podrá realizar ninguna acción.
# Nice to haves
* Autenticacion de jugadores por google account
* Motor de reglas de juego: Deberá habilitar o disparar automaticamente acciones de un jugadores de acuerdo a las reglas de las cartas.
