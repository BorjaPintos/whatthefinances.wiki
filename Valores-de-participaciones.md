Aquí se podrá ver y añadir los valores de las posiciones.

La vista general cuando ya se tienen muchos valores sería algo así:

![valores partipiaciones](https://github.com/BorjaPintos/whatthefinances/assets/7646824/89484180-27a2-465a-85fc-cbd8330f12ff)

Si no hay registros previos se mostrarán con un guion (-), y si no se introducen datos en el mes actual, aparecerá 0€. (Posiblemente se cambie esto a otro guion)

Por el momento, esta sección no está automatizada con ninguna API de tercero, y ahora mismo es responsabilidad del usuario introducir este seguimiento a mano, se está planeando que pueda ser un enfoque híbrido, donde se podrían pedir actualizaciones diarias y que por otro lado pueda el usuario introducir los valores que correspondan (si por ejemplo es un producto raro que no tenga un ISIN, por ejemplo algo de coleccionismo, o que no esté registrado en el API del tercero)

El formulario para añadir un valor es muy simple, vasta introducir el día y hora, el producto y el valor en ese instante:

![añadirvalor](https://github.com/BorjaPintos/whatthefinances/assets/7646824/5f10c0d0-09b3-429d-9082-1e633b61a508)

Con estos valores se actualizarán las [posiciones abiertas](https://github.com/BorjaPintos/whatthefinances/wiki/Posiciones-abiertas), mostrando el color y datos adecuados con el valor más actualizado posible.