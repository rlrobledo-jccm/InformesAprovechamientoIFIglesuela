# Aprovechamientos tras incendio

App web para el móvil que sirve para preparar los informes de aprovechamiento forestal de las parcelas quemadas:

1. **Mapa:** se seleccionan sobre la ortofoto PNOA los recintos SIGPAC de pinar de cada solicitud.
2. **Madera:** calcula el volumen a extraer de cada recinto a partir de su distancia media entre pies y de los % de pies y de extracción por clase diamétrica. Cada recinto puede tener su propia densidad y especies. Usa las tarifas y alturas del IFN3.
3. **Informe:** rellena el modelo de *Informe de Aprovechamiento Forestal – Modificación de Cubierta Vegetal* y lo descarga en Word, con un croquis sobre ortofoto PNOA al final.

Se puede instalar en el móvil como una app (PWA). No necesita tienda de aplicaciones.

## Contenido del repositorio

| Archivo | Qué es |
| --- | --- |
| `index.html` | La app |
| `js/core.js` | Cálculo de volúmenes (IFN3) y generación del Word |
| `data/parcelas.json` | Recintos SIGPAC (generado desde el KML) |
| `data/plantilla.json` | Modelo de informe Word preparado con marcadores |
| `manifest.webmanifest`, `sw.js`, `icons/` | Lo necesario para instalarla en el móvil y usarla con poca cobertura |
| `tools/kml_a_json.py` | Convierte un KML nuevo en `data/parcelas.json` |
| `tools/preparar_plantilla.py` | Convierte el modelo .docx en `data/plantilla.json` |

## 1. Publicarla en GitHub Pages

1. En GitHub, crea un repositorio nuevo (por ejemplo `aprovechamientos-incendio`).
2. Pulsa **Add file → Upload files** y arrastra **todo el contenido** de esta carpeta, con sus subcarpetas. Pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Build and deployment* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Guarda.
4. Al cabo de uno o dos minutos la app estará en `https://TU-USUARIO.github.io/aprovechamientos-incendio/`.

> **Privacidad.** Con una cuenta gratuita, GitHub Pages solo publica repositorios públicos. Lo que se publica son los recintos SIGPAC y el modelo de informe. Las solicitudes que se rellenan (titulares, teléfonos…) **no se suben a ningún sitio**: se guardan solo en el navegador de cada dispositivo. Si el repositorio tiene que ser privado, hace falta un plan de pago de GitHub o alojar la carpeta en un servidor propio (vale cualquiera con HTTPS).

## 2. Instalarla en el móvil

Abre la dirección de la app con cobertura y:

- **Android (Chrome):** menú ⋮ → **Instalar aplicación** (o *Añadir a pantalla de inicio*).
- **iPhone (Safari):** botón **Compartir** → **Añadir a pantalla de inicio**.

Aparecerá el icono del pino y se abrirá a pantalla completa, como una app.

### Buscar recintos

En el mapa se puede buscar por **polígono**, **parcela** y **recinto**. Cualquiera de los tres puede quedar en blanco: por ejemplo, solo polígono y parcela muestra todos los recintos de esa parcela.

### Volumen por recinto

En **Madera** hay una tabla con todos los recintos de la solicitud: superficie, pies/ha, extracción por hectárea y volumen a extraer, con el total arriba.

- **Datos propios de cada recinto:** al tocar un recinto se ven y cambian sus datos de masa (especies, distancia media, % por clase diamétrica, % de extracción), así que cada recinto puede tener su propia densidad.
- **Recintos nuevos:** copian los datos del último recinto que tenga datos, de modo que normalmente solo hay que cambiar la distancia media.
- **Copiar datos:** **Copiar estos datos a todos los recintos** y **Copiar datos de otro recinto** sirven para rellenar rápido.

En el informe:
- **Tabla de maderas:** suma los recintos por especie. El modelo admite dos especies; si en la solicitud hay más, la app avisa.
- **Localización:** cada recinto lleva en Observaciones su uso SIGPAC, su volumen y su densidad.
- **Pies/ha de la vegetación y densidad final:** son medias ponderadas por superficie.
- **Pendiente media:** si se deja en blanco, se rellena con la media del SIGPAC.

### Fotos y anexo fotográfico

En la pestaña **Fotos** se hacen fotos con la cámara (**📷 Hacer foto**) o se añaden de la galería. De cada foto se puede escribir o dictar una descripción, cambiar el orden con ↑ ↓ o borrarla.

**Georreferenciación.** La posición de cada foto se toma así, por este orden:

1. Del **GPS guardado en la foto** (datos EXIF), si lo tiene.
2. De la **posición del móvil** en el momento de hacerla con *Hacer foto*.
3. **A mano:** con **◎ Mi posición** o con **Situar en el mapa** (tocando el punto en el mapa).

Las coordenadas se muestran en UTM (ETRS89, huso 30). Las fotos salen numeradas en el mapa de la app y en el croquis del informe.

Las fotos se reducen a 1.600 px para que no ocupen demasiado y se guardan en el móvil.

Si la solicitud tiene fotos, el informe Word lleva al final un **anexo fotográfico**: una tabla de dos columnas, con las fotos ajustadas al ancho de la celda y, en la fila de debajo, el pie de cada foto: número, coordenadas UTM y, si la tiene, la descripción.

**Orden del final del informe:** firma, croquis en página nueva y, después, el anexo fotográfico en otra página.

**Copias:** *Exportar copia* incluye las fotos, así que el archivo puede ocupar varios MB.

### Dictado sin cobertura

El botón de micrófono de la app usa el reconocimiento de voz del navegador, que normalmente necesita conexión. Hay dos formas de dictar sin cobertura:

1. **En la propia app:** con WiFi, pulsa *Informe → Preparar dictado sin conexión*. Si el navegador del móvil lo admite, descarga el español y el micrófono de la app funciona sin red. Si no lo admite, la app lo dice.
2. **Con el micrófono del teclado del móvil** (funciona en cualquier campo):
   - **Android (Gboard):** descarga el español para dictado sin conexión en los ajustes de dictado por voz del teclado.
   - **iPhone:** activa el dictado en *Ajustes → General → Teclado*. En muchos idiomas, el español entre ellos, se procesa en el propio iPhone.

### Recortar parcelas (pastos y otras zonas que no se aprovechan)

Cuando una parcela quemada incluye pastos u otras zonas sin pinar, se recorta en el mapa:

1. Toca la parcela (ya añadida a la solicitud) y pulsa **✂ Recortar**.
2. Elige el modo:
   - **Excluir zona:** se dibuja el contorno de los pastos, que se restan.
   - **Conservar solo zona:** se dibuja el contorno del pinar y se descarta el resto.
3. Toca el mapa punto a punto siguiendo el contorno. **◎ Mi posición** añade un punto donde estás, para ir recorriendo el límite a pie, y **↶ Punto** borra el último.
4. Pulsa **Aplicar**.

Se pueden hacer varios recortes en una misma parcela; **Quitar recortes** devuelve la parcela a su forma original.

Desde ese momento solo cuenta la superficie recortada: la superficie de la parcela, los pies y el volumen a extraer, las UTM (centro de la zona recortada) y el informe. En Observaciones de la localización se anota la superficie excluida. En el croquis, las zonas excluidas aparecen rayadas en gris.

### Ortofoto sin conexión

Antes de ir a una zona sin cobertura, pulsa **⤓ Foto** en el mapa:

- **Zona:** las parcelas de la solicitud, la vista actual o todo el incendio.
- **Detalle:** el recomendado es el zoom 18 (~0,5 m). La app indica cuántas fotos y cuántos MB va a bajar.

Lo descargado se ve en el mapa sin conexión y sirve también para hacer el croquis. Se guarda en el móvil hasta que pulses **Borrar descargas**.

**Cómo hace el croquis sin conexión:**
- **Fuentes:** compone la ortofoto con las fotos descargadas. Las pide primero al WMTS del IGN y, si ese servidor no permite usarlas en la app, al servicio de teselas PNOA del IDEE (`tms-pnoa-ma.idee.es`), que es la misma ortofoto.
- **Si ninguna fuente lo permite:** al terminar la descarga lo avisa. Las fotos servirán para ver el mapa, pero no para el croquis.
- **Alternativa que siempre funciona:** en el mapa, encuadra las parcelas, haz una captura de pantalla del móvil y en *Informe* pulsa **Usar captura del mapa**. Esa imagen irá como croquis en el Word.

### Dictado por voz

Cada campo de texto tiene un botón de micrófono. Al pulsarlo se dicta en español; al volver a pulsarlo, o al dejar de hablar, se para.

- **Textos largos** (observaciones): se puede decir «coma», «punto», «punto y seguido», «punto y aparte» o «nueva línea».
- **Números** (por ejemplo, la distancia entre pies): «cuatro coma cinco» se escribe 4,5.
- **Permisos y conexión:** la primera vez el móvil pide permiso para el micrófono. El dictado necesita conexión, porque usa el servicio de voz de Google o de Apple.
- **Si el botón no aparece o no funciona** (pasa en algunos iPhone con la app instalada): usa el micrófono del propio teclado, que funciona en todos los campos.

### Uso con poca cobertura

- **La primera vez:** abre la app con conexión para que se guarde en el móvil.
- **Sin cobertura:** funcionan el formulario, los cálculos y la descarga del Word.
- **Mapa:** usa la ortofoto descargada con **⤓ Foto** y, además, las zonas ya vistas con conexión (hasta unas 3.000 fotos).
- **Croquis:** con conexión descarga la ortofoto del IGN. Sin conexión, usa las fotos descargadas; si no hay, sale sin ortofoto.
- **Copias:** las solicitudes se guardan en cada dispositivo. Para pasarlas a otro, usa *Informe → Exportar copia* y luego *Importar copia* en el otro.

## 3. Actualizar los recintos (otro incendio o un KML corregido)

Necesitas Python 3 en el ordenador.

```bash
python tools/kml_a_json.py QuemadoxParcelaCatastral.kml data/parcelas.json
```

Admite dos tipos de KML:

- **Recintos SIGPAC** (el actual): campos `POLIGONO`, `PARCELA`, `RECINTO`, `USO_SIGPAC`, `Superficie` (ha) y `PDTE_MEDIA`. Las UTM se calculan en el centro de cada recinto (ETRS89, huso 30).
  - **Si el KML trae dos capas** (recintos completos y recintos cortados por el límite del incendio), se usa la cortada, que es la de menor superficie total. La superficie se toma de su campo `Superficie`, y la pendiente media de la capa completa, emparejando por polígono, parcela y recinto.
- **Parcelas catastrales:** `MASA`, `PARCELA` y la superficie en `Shape_Area` (ha) o `AREA` (m²).

Después:

1. Abre `sw.js` y sube la versión: `const VERSION = 'v2';`. Así los móviles descargan los datos nuevos.
2. Sube a GitHub `data/parcelas.json` y `sw.js`.

En los móviles, al abrir la app se vacían las parcelas de las solicitudes guardadas, porque ya no corresponden a la capa nueva. La app avisa.

> Desde la propia app, *Informe → Cargar otro KML* sirve para una prueba rápida, pero ese KML solo dura hasta que se recarga la app.

## 4. Cambiar el modelo de informe

```bash
python tools/preparar_plantilla.py modelo.docx data/plantilla.json
```

El script está hecho para la maqueta actual del modelo, la de 2026. Si cambia la estructura de las tablas del Word, hay que adaptarlo.

## Cálculo del volumen

- **Pies/ha:** 10.000 / d² en marco cuadrado, y 10.000 / (d² · √3/2) al tresbolillo. d es la distancia media entre pies, en metros.
- **Pies por clase diamétrica:** pies/ha × % estimado de esa clase.
- **Volumen con corteza por pie:** V (dm³) = p · d(mm)^q · h(m)^r. Es el modelo 11 del IFN3, forma de cubicación 2.

| Especie | p | q | r | Tarifa y alturas |
| --- | --- | --- | --- | --- |
| *Pinus pinaster* | 0,0004474 | 2,01474 | 0,87153 | IFN3 Toledo |
| *Pinus pinea* | 0,0016180 | 1,72090 | 1,02968 | IFN3 Toledo |
| *Pinus halepensis* | 0,0011788 | 1,89153 | 0,71216 | IFN3 Cuenca (en Toledo no tiene tarifa propia) |

- **Altura:** sale del listado 406 del IFN3 (altura media por especie, clase diamétrica y calidad). Por defecto se usa la calidad "Todas". Si se indica una altura medida, tiene prioridad.
- **Clases del informe:** las clases diamétricas del IFN (10, 15, 20…) se pasan a las del informe: <20, 20–24, 25–29, … y ≥50.

Fuentes: [IFN3 Toledo](https://www.miteco.gob.es/content/dam/miteco/es/biodiversidad/servicios/banco-datos-naturaleza/45_Toledo_tcm30-293894.pdf) · [IFN3 Cuenca](https://www.miteco.gob.es/content/dam/miteco/es/biodiversidad/servicios/banco-datos-naturaleza/16_Cuenca_tcm30-293887.pdf) · Ortofoto y mapa base: © IGN-CNIG (PNOA).

## Opcional: generar una app instalable (.apk) para Android

Con la app ya publicada en GitHub Pages:

1. Entra en [pwabuilder.com](https://www.pwabuilder.com) y pega la dirección de la app.
2. Elige **Android → Generate package**. Te da un .apk/.aab que se puede instalar directamente o subir a Google Play.

Para iPhone no hace falta: basta con *Añadir a pantalla de inicio*.
