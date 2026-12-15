# Evidencia visual · Gestor de Notas Cuaderno

[Comparativas y auditoría de las pantallas restantes](restantes/README.md)

Capturas de Chromium a 1440 × 920 y 390 × 844 CSS px. «Antes» corresponde a
`origin/main` (`f469b25`); «después», a la rama de identidad. Se usó la misma nota
ficticia con respuestas de API y sesión simuladas en localhost. No se probó
el portal ni se desplegó.

| Vista | Escritorio claro | Escritorio oscuro | 390 px claro | 390 px oscuro |
| --- | --- | --- | --- | --- |
| Biblioteca y editor | [Antes](./antes-cuaderno-escritorio-claro.png) · [Después](./despues-cuaderno-escritorio-claro.png) | [Antes](./antes-cuaderno-escritorio-oscuro.png) · [Después](./despues-cuaderno-escritorio-oscuro.png) | [Antes](./antes-cuaderno-390-claro.png) · [Después](./despues-cuaderno-390-claro.png) | [Antes](./antes-cuaderno-390-oscuro.png) · [Después](./despues-cuaderno-390-oscuro.png) |

Biblioteca abierta con el filtro activo en móvil: [claro](./despues-biblioteca-390-claro.png)
y [oscuro](./despues-biblioteca-390-oscuro.png).

## Verificación

- Node 22: **11/11** pruebas existentes. Build de producción para
  `/gestor-notas/`: **813,66 kB** iniciales y **207,26 kB** estimados de
  transferencia.
- axe-core 4.12: **6 auditorías, 0 infracciones**. Se probó el filtro de la
  biblioteca en móvil y se abrió el diálogo existente de nueva página desde
  el botón `Nueva nota`. Cuatro comprobaciones adicionales del acceso local
  (sesión simulada no autenticada) tampoco notificaron infracciones.
- axe no infiere el fondo de un papel rayado. Cálculo WCAG contra el color más
  desfavorable del renglón: texto del editor **10,36:1** en claro y **8,86:1**
  en oscuro; texto secundario **4,68:1** y **5,08:1**, respectivamente.
  Botón primario: **6,70:1** y **8,87:1**.
- Se comprobó la carga local de latin y latin-ext de Newsreader y que la
  aplicación no hizo peticiones a otros hosts durante las verificaciones.

## Qué revisar

- En la nota abierta, comprobar el lomo de tela, el margen y los renglones del
  papel, la cinta y la legibilidad de Newsreader.
- A 390 px, buscar un título con la biblioteca inicialmente cerrada. Usar
  `Nueva nota` y confirmar que abre el formulario existente. Las acciones por
  sección se mantienen para elegir explícitamente dónde crear la página.
- Los colores elegidos para los documentos se conservan. No se cambiaron rutas,
  API, autosave, permisos ni autenticación.
