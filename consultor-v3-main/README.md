# Ruta de Comercios

Aplicación web local para visualizar comercios, ordenar por cercanía, crear rutas y registrar visitas.

## Iniciar

La opción recomendada es servir la carpeta por HTTP. Abre PowerShell en esta carpeta y ejecuta:

```powershell
py -m http.server 4173
```

Después abre `http://localhost:4173` en el navegador. Así el navegador puede cargar `base_datos.csv` automáticamente y permite la geolocalización en localhost.

Si abres `index.html` directamente, el navegador bloquea la lectura automática del CSV por seguridad. La app ahora muestra **Elegir CSV**: selecciona `base_datos.csv` la primera vez. El navegador guarda una copia local para las siguientes aperturas; puedes elegir otro CSV cuando quieras actualizar los datos. Las teselas del mapa y la geolocalización deben usarse con la opción HTTP, no desde `file://`.

Pulsa **Usar mi ubicación** y permite el acceso de ubicación. La opción **Abrir ruta** envía los comercios seleccionados a Google Maps.

Los registros de visita (motivo, notas y fecha) se guardan en el navegador de este equipo. El archivo CSV original no se modifica.
