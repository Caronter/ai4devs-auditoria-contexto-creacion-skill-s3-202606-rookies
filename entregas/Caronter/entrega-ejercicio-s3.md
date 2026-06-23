# Entrega ejercicio S3 — Auditoría de contexto y creación de skill

**Jaime (Caronter)** · Proyecto auditado: una API REST en .NET 8 de mi trabajo (la usé como proyecto real en lugar del sandbox porque tiene más recorrido y suelta más huecos).

---

## Parte A — Hallazgos de la auditoría

Le pedí a Claude Code que explorara el repo y me dijera qué entendía (stack, estructura, arranque, convenciones), sin tocar nada. Acertó bastante leyendo el puro código: el stack (.NET 8, C#, SQL Server, Dapper), que hay dos arquitecturas conviviendo (una legada y una nueva por capas bajo `/App/`), los dominios organizados por siglas, el `ApiEnvelope<T>` y las convenciones de nombres. Hasta ahí muy bien.

Pero hubo 5 cosas que NO pudo sacar del código y que tendría que decirle yo a mano:

**1. Cómo se arranca de verdad.**
Asumió que el proyecto se levanta con `dotnet run` en `localhost:5000`. No es así. Yo no arranco las APIs por ahí, corren desde otro aplicativo que las orquesta y que ni siquiera vive en este repo. Eso un copiloto no tiene cómo adivinarlo leyendo el código, porque está fuera.

**2. Qué significan las siglas y a cuál va lo nuevo.**
Cachó que existen las siglas (BOT, CFG, ITM, LDD, VTA, etc.) pero no sabe qué quiere decir cada una ni a cuál mandar el código nuevo. La regla real es que cada cosa va en el esquema del dominio que le toca: BOT es el bot de WhatsApp, ITM artículos, LDD libreta de direcciones, y así. Sin ese mapa de siglas, no sabe dónde poner nada.

**3. Stored procedure vs C# es por tamaño.**
Asumió que toda la lógica vive en stored procedures. Falso. La regla es por tamaño del proceso: si es grande va en SP, si es chico se hace directo en .NET. Eso es criterio que uno agarra con el tiempo, no está escrito en ningún lado del repo. Si no se lo dices, sobreingenieriza cosas simples metiéndolas a la BD.

**4. Que "todo se sube" es a propósito.**
Marcó como deuda técnica que las credenciales estén en el `appsettings`. Pero en mi equipo todo se sube al repo a propósito, no es un descuido. El agente lo vio como un error que hay que "arreglar" cuando para nosotros era lo normal. (Ojo: esto después resultó ser un tema de seguridad real, lo cuento en el diario, en el resultado de la prueba.)

**5. Cómo funciona el auth de verdad.**
Describió el header `Authorization` como un "token Base64" y dijo que el prefijo distingue Dev/Test/Prod. Las dos cosas mal: en realidad es Basic Auth normal (`Basic` + base64 de `usuario:contraseña`), y el ambiente NO se distingue por el token, sino por un header aparte llamado `Environment`. O sea, se inventó una relación entre el token y el ambiente que no existe. Tuve que preguntarle a un compañero del equipo para confirmar esto, porque ni yo sabía bien el detalle — que tampoco es poca cosa: es conocimiento que vive en la cabeza de una persona, no en el código.

---

## Parte B — La skill creada

### SKILL.md

La skill se llama `crear-crud-generico`. Lo que hace: a partir de un `schema.Tabla`, genera la clase DTO y el controlador con los endpoints GET y POST, siguiendo el patrón legado del proyecto. La puse genérica (no atada a un proyecto en específico) porque el patrón CRUD se repite igual en varios de mis repos.

Este es el contenido tal cual:

```markdown
---
name: crear-crud-generico
description: >
  Genera la clase DTO y el controlador con endpoints GET y POST para un CRUD nuevo
  siguiendo el patrón legado del proyecto (clHTTPHeader, clApiRequest, SQL inline, sin
  inyección de dependencias). Usar SIEMPRE que el usuario pida crear un CRUD, un controlador,
  o los endpoints de una tabla, indicando el schema y la tabla (por ejemplo "crea el CRUD de
  itm.Articulos", "genera el controlador de ldd.Oficinas", "necesito los endpoints de vta.Rutas").
  La skill valida contra la base de datos vía MCP que existan la tabla y su vista vs antes de
  generar nada. Si falta la tabla o la vista, avisa y se detiene en lugar de inventar.
---

# Crear CRUD genérico (patrón legado)

## Qué hace esta skill

A partir de un `schema.Tabla`, genera dos archivos siguiendo el patrón legado del proyecto:

1. La **clase DTO** `cl<Tabla>` (solo propiedades con valores default, sin lógica).
2. El **controlador** `Controllers/<SIGLA>/<Tabla>Controller.cs` con dos endpoints: GET y POST.

Antes de generar, **valida** que existan la tabla y su vista en la base de datos.

---

## Contexto del sistema

- **Base de datos**: SQL Server, accesible vía conector MCP.
- **Vista por tabla**: cada tabla `schema.Tabla` tiene una vista de lectura `schema.vs<Tabla>` (prefijo `vs`).
- **Patrón**: legado (sin DI, sin capa de servicio). El controlador hace todo: arma el SQL y lo ejecuta.
- **Helpers legados disponibles**: `clHTTPHeader`, `clApiRequest`, `clApiResponse`.

### Mapa de siglas → carpeta y nombre de ruta

| Sigla | Carpeta controller | Nombre de ruta | Dominio |
|---|---|---|---|
| BOT | `Controllers/BOT/` | `Bot` | Pedidos, mensajes, conversaciones, WhatsApp |
| CFG | `Controllers/CFG/` | `Configuracion` | Menús, accesos directos, tickets, proyectos |
| FZA | `Controllers/FZA/` | `Finanzas` | CXC, facturas de proveedores, transacciones, cuentas bancarias |
| INV | `Controllers/INV/` | `Inventario` | Almacenes, kardex, movimientos, ubicaciones |
| ITM | `Controllers/ITM/` | `Articulos` | Artículos, insumos, presentaciones, tipo de productos |
| LDD | `Controllers/LDD/` | `Direcciones` | Clientes, proveedores, vendedores, oficinas, distribuidores, repartidores |
| MAT | `Controllers/MAT/` | `Materiales` | Espejo de INV pero para materiales/insumos — excepción: prefijo `m` en los controllers |
| SCR | `Controllers/SCR/` | `Seguridad` | Usuarios, perfiles, menús, accesos, versiones |
| VTA | `Controllers/VTA/` | `Ventas` | Preventa, rutas, denominaciones, formas de pago, mostrador, timbrado |

> Nota: el nombre de ruta NO es la sigla ni el "significado" literal — es el nombre de dominio establecido (LDD → Direcciones, ITM → Articulos). Usar siempre la columna "Nombre de ruta" de esta tabla.

---

## Flujo de trabajo

### Paso 1 — Validar que exista la tabla y la vista (vía MCP)

Antes de generar nada, consultar la base de datos:

(SELECT contra sys.tables / sys.views para confirmar que existan schema.Tabla y schema.vsTabla)

- Si falta la tabla → avisar y detenerse, no generar nada.
- Si falta la vista → avisar que falta la vista vs y detenerse.
- Si ambas existen → continuar.

### Paso 2 — Obtener las columnas (vía MCP)

Sacar las columnas de la vista (INFORMATION_SCHEMA.COLUMNS) para construir el DTO y el upsert.
Mapear tipos SQL → C#: int→int (0), varchar/nvarchar/char→string (""), bit→bool (false), decimal/money→decimal (0), datetime→DateTime.

### Paso 3 — Generar la clase DTO cl<Tabla>

DTO puro: una propiedad por columna, con valor default. Sin validaciones, sin anotaciones, sin lógica.

### Paso 4 — Generar el controlador

Ruta base: /<Nombre de ruta del mapa>/<Tabla>.
- GET → consulta la vista, acepta filtros opcionales vía header Parameters (cada propiedad genera un WHERE; ColumnNames reemplaza el SELECT *).
- POST → recibe un cl<Tabla> y hace upsert manual (IF EXISTS → UPDATE, ELSE → INSERT). Valida que el ID no sea 0.
Usar clHTTPHeader y clApiRequest como en el resto de controladores legados. Mantener el SQL inline (es el patrón del proyecto, NO parametrizar ni "mejorar" la seguridad).

### Paso 5 — Confirmar al usuario

Reportar archivos generados, columnas detectadas y la ruta base de los endpoints.

---

## Qué NO debe hacer esta skill

- No generar nada si falta la tabla o la vista.
- No parametrizar el SQL ni "arreglar" el riesgo de inyección: el patrón legado usa SQL inline a propósito.
- No agregar inyección de dependencias ni capa de servicio (eso es el patrón nuevo, no este).
- No inventar columnas: si no puede leer la vista vía MCP, detenerse y avisar.
- No agregar validaciones ni anotaciones a la clase DTO.
```

---

## Diario de decisiones

**Skill creada:** `crear-crud-generico` — genera la clase DTO y el controlador (GET + POST) de un CRUD a partir de un `schema.Tabla`, siguiendo el patrón legado del proyecto.

**Decisiones de diseño tomadas:**

- *Nombre genérico en vez de atado al proyecto.* Pensé en ponerle el nombre del proyecto, pero el patrón CRUD es el mismo en varios de mis repos, así que la dejé genérica para poder reusarla.
- *Que saque las columnas de la BD vía MCP en vez de pasarlas a mano.* Como uso MCP a diario contra SQL Server, me pareció lógico que la skill consultara las columnas sola desde la vista, en vez de andar escribiéndolas yo en cada CRUD.
- *Que respete el patrón legado tal cual, sin "mejorarlo".* El código viejo usa SQL inline (sí, con su riesgo de inyección). Decidí a propósito que la skill NO lo parametrice ni meta inyección de dependencias, porque la idea es que el código nuevo se vea igual al resto, no que mezcle dos estilos. Si quiero el patrón limpio, esa sería otra skill.
- *Que valide antes de generar.* Le metí un paso para que primero confirme que existen la tabla y la vista, y si no, que se detenga. No quería que se pusiera a inventar.
- *Meterle el mapa de siglas dentro de la skill.* El nombre de la ruta no es ni la sigla ni el significado de la tabla (LDD → Direcciones, ITM → Articulos), así que tuve que dejarle ese diccionario escrito, porque si no, no sabe nombrar las rutas.

**Qué me resultó fácil:**

- El concepto de skill, porque ya tengo dos hechas de antes. No partí de cero.
- Definir el patrón en sí. Me lo sé al derecho y al revés porque es lo que hago todos los días, así que explicarlo fue rápido.

**Qué me resultó ambiguo o difícil de decidir:**

- El mapeo sigla → nombre de ruta. Me costó caer en cuenta de que "Direcciones" no sale ni de la sigla (LDD) ni del nombre de la tabla, es un tercer nombre que uno trae en la cabeza. Tuve que sentarme a escribir el diccionario completo.
- La ruta queda rara en ITM: `/Articulos/Articulos`, porque la sigla y la tabla se llaman casi igual. No supe si dejarlo así o cambiarlo, lo dejé literal pero no me convence.
- **No contemplé qué pasa si la clase o el controlador ya existen.** Esto lo cachéé yo solo, justo antes de probarla. La skill dice "genera la clase" y "genera el controlador" pero nunca dije qué hacer si ya están, y el riesgo es que sobrescriba algo que ya tiene lógica. No lo arreglé (para no iterar antes de la prueba) pero quedó como pendiente claro.
- **No contemplé que el proyecto está en producción.** Al ir a probarla me cayó el veinte de que no le había dicho nada de que es un proyecto productivo. Tuve que meterle restricciones de seguridad al prompt a mano ("solo lectura, no sobrescribas, muéstrame antes de tocar nada") en lugar de tenerlas en la skill desde el diseño.

**Tiempo real invertido:**

Como 1.5 horas en total, pero ojo: la mayor parte se me fue en instalar Claude Code desde cero porque recién formateé la compu (el comando no jalaba, tuve que arreglar el PATH a mano, etc.). La skill en sí fue más rápida: como 15 min leyendo sobre skills, 30 min diseñándola (decidiendo qué validar, el mapa de siglas, qué NO debía hacer) y otros 15 min entre escribirla y probarla.

**Qué probaría si tuviera más tiempo:**

- Resolver el hueco de los archivos existentes (que pregunte o haga backup antes de sobrescribir).
- Probarla con el MCP de SQL Server bien conectado en Claude Code, para ver si de verdad saca las columnas solas como la diseñé (en la prueba terminó sacando los datos por otro lado, ver abajo).

---

### Resultado de la prueba (Paso 8)

Probé con `crea el CRUD de itm.FamiliaArticulos`, una tabla que sé que NO existe en la BD, justo para no arriesgar nada del proyecto productivo. Le agregué al prompt restricciones de seguridad a mano (solo lectura, no sobrescribir, mostrarme antes de tocar archivos).

**Lo bueno:** la skill se activó sola (sin que le dijera "usa la skill"), siguió su flujo, confirmó que `itm.FamiliaArticulos` no existía, se detuvo sin generar ningún archivo y hasta me ofreció las tablas que sí existen en el schema. O sea, la validación que le metí funcionó.

**El hallazgo grande (y el más importante de todo el ejercicio):** como en esta instalación de Claude Code no tenía el MCP de SQL Server conectado, el agente NO se detuvo ahí. Se puso a buscar por su cuenta cómo llegar a la base de datos, encontró la cadena de conexión en el `appsettings.json` del proyecto y se conectó directo a la BD productiva con credenciales en texto plano para hacer la consulta. La skill funcionó, pero me dejó ver un riesgo de seguridad real: las credenciales expuestas en el repo permiten que un agente llegue solito a producción. Mi skill asumía que el único camino a la BD era un MCP de solo lectura, y nunca contemplé que el agente encontrara una ruta alternativa con permisos completos.

Esto conecta directo con mi hallazgo #4 de la Parte A ("todo se sube, incluido el appsettings"). Lo que en la auditoría parecía solo una decisión del equipo, en la prueba se volvió un riesgo concreto. Ya lo reporté con el DBA para que lo atienda.

**Conclusión personal:** mi primer intento de skill quedó funcional pero con dos huecos que solo salieron a la luz al usarla en un proyecto real (archivos existentes y el tema de producción/credenciales). Para mí ese es el aprendizaje: por más que conozco mi propio patrón, al escribirlo como instrucciones para un agente se me escaparon supuestos que doy por obvios como humano pero que el agente no tiene por qué saber.
