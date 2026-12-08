.# CSS-
HALLAZGOS
haciendo el trabajo qie tuvimos que hacer que era la mision dos y la mision 3 caimos en cuenta que a medida que ma cosas le meiamos a nuestra oagina web mas problemas podian salir de ellos ejemplo con el root como cada vez teniamos mas colores de distintos lugares teniamos que odenarlos de manera efectiva de manera que si cambiabamos un color en root se cambiaran los correspondientes que tiene que ver tmabien los espaciados tuve un problema con los archivos de px y %

## Hallazgos: Arquitectura Total con Flexbox

1. **Control del Pie de Página (`min-height: 100vh` y `flex-direction: column`):**  
   Al aplicar `display: flex`, `flex-direction: column` y `min-height: 100vh` al contenedor global (`.pagina`), aseguramos que la estructura ocupe siempre el 100% del alto de la pantalla. Al darle `flex: 1` al `.contenedor` central, este absorbe todo el espacio disponible y empuja automáticamente el `.pie` hacia el borde inferior.

2. **Reemplazo de márgenes laterales con `gap`:**  
   Usar `gap: var(--espaciado-medio)` directamente en `.menu__lista` y `.lateral__lista` permitió separar los enlaces de manera uniforme sin tener que escribir márgenes individuales ni reglas extra para limpiar el margen del último elemento.

3. **Tarjetas resistentes con BEM + Custom Properties + Flexbox:**  
   Combinar la nomenclatura BEM, nuestras variables CSS de espaciado y Flexbox (`flex-direction: column` en `.tarjeta` + `flex-grow: 1` en `.tarjeta__descripcion`) hizo que la descripción actúe como un resorte flexible. Así, sin importar si un vehículo tiene más o menos texto descriptivo, todas las tarjetas conservan la misma altura y los botones de compra quedan milimétricamente alineados en la base.cd 