# Registro de sesión — 11 de diciembre de 2026

Rama: `modificaciones-tommy`, sobre el PR #4 ya mergeado. Sin push.

## Varias categorías en la Tipología
- **Directorio:** la Tipología acepta varias categorías separadas por coma, por ejemplo `Boutique Vintage, Feria americana`.
  - El local suma una etiqueta (Vintage, Segunda mano o Feria americana) por cada categoría.
  - Aparece al elegir cualquiera de ellas en el filtro Tipo del mapa y en "¿Qué buscás?" de Armá tu recorrido.
  - En la ficha, las etiquetas siguen el orden de la hoja.
- También se reconocen las categorías escritas con "y", que ya estaban en la hoja.
  - Antes, "Mottai Vintage" (`Vintage y segunda mano`) y "Galería 5ta Avenida" (`Vintage, segunda mano y feria americana`) no aparecían con ningún filtro de Tipo.
  - Ahora aparecen con cada una de sus categorías.
- "Sophie's Closet" tiene Tipología `Showroom`, que no es ninguna de las tres etiquetas. Solo aparece con el filtro en "Todos".
- La tabla fija de Tipologías (`classificationByType`) se reemplazó por la lectura de cada categoría (`classify` en `data.js`).
- **Agenda:** la Tipología se muestra tal como está escrita, también con varias categorías. La Agenda no tiene filtros.

## Verificación
- `npm test`: core 39 (se sumó la prueba de varias categorías), aportes 16.
- **Directorio real (66 locales), filtro Tipo:**

| | Antes | Ahora |
|---|---|---|
| Vintage | 28 | 30 |
| Segunda mano | 32 | 34 |
| Feria americana | 3 | 4 |

## Decisión
- La Agenda no lleva filtro por categoría (confirmado el 13/12). Muestra la Tipología tal como está escrita.
