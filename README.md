# ANGULO · Sistema de gestión integral para un taller naval

Sistema web que diseñé, desarrollé y mantengo para **Taller Naval Angulo** (Punta Alta, Argentina), donde trabajo en el área administrativa. Nació de un problema concreto: el control de asistencia, las horas y los trabajos del personal se llevaban a mano y por separado. Hoy se concentran en una sola aplicación que el taller usa todos los días, desde la PC de la oficina y desde el celular.

> Este repositorio publica el paquete de actualización de interfaz **V11.6**. El sistema completo está en producción con datos reales del personal, así que el código integral y la base de datos no son públicos.

## El problema

- El reloj de fichaje facial registraba las entradas y salidas, pero esos datos no se cruzaban con nada.
- Las horas de cada quincena, los legajos, los trabajos y los gastos estaban en planillas distintas.
- No había una forma rápida de ver, desde el celular, quién estaba trabajando y cuántas horas llevaba cada persona.

## Qué hice

1. **Relevamiento:** entendí cómo trabajaba el taller y qué información necesitaba cada persona.
2. **Diseño y desarrollo:** hice una aplicación web con módulos separados y permisos por rol.
3. **Integración:** conecté el sistema con el reloj facial del taller, que se sincroniza en segundo plano.
4. **Implementación y soporte:** la instalé en la PC del taller, la publiqué como app en los celulares y voy sacando actualizaciones, como esta V11.6, a partir de lo que piden los usuarios.

## Módulos

| Módulo | Para qué sirve |
|---|---|
| **Hoy** | Panel del día: quién fichó y el estado del personal |
| **Personal** | Vista rápida del equipo desde el celular |
| **Fichaje** | Registro y corrección manual de entradas y salidas |
| **Quincena** | Horas trabajadas por persona en cada quincena |
| **Trabajos** | Seguimiento de los trabajos del taller *(administración)* |
| **Calendario** | Agenda y novedades *(administración)* |
| **Legajos y costos** | Datos del personal y costo de horas *(administración)* |
| **Documentación** | Documentación del personal *(administración)* |
| **Gastos** | Registro de gastos *(administración)* |
| **Reloj facial** | Estado y sincronización con el reloj biométrico *(administración)* |
| **Usuarios** | Alta de usuarios y roles *(administración)* |

## Aspectos técnicos

- **Backend:** Python + Flask, servido con Waitress en la PC del taller.
- **Base de datos:** local, con verificación del esquema al iniciar y **backup automático diario**.
- **Integración con hardware:** conector propio para el reloj de fichaje facial (Hikvision), que sincroniza en segundo plano.
- **App móvil:** PWA (manifest + service worker) que se instala en iPhone y Android desde el navegador.
- **Acceso remoto seguro:** por HTTPS, a través de una red privada (Tailscale), sin exponer el servidor a internet.
- **Roles y permisos:** la administración ve todos los módulos; el resto de los usuarios, solo los operativos.
- **Operación:** registro de eventos del servidor, control para no iniciar dos instancias a la vez y actualizaciones con un script de un clic (`ACTUALIZAR_ANGULO_UI.bat`).

## Novedades de la V11.6

- Se quitó la opción "Instalar ANGULO" de la pantalla de ingreso y de la barra superior: la app ya está instalada en los dispositivos del taller.
- Personal, fichajes, trabajos, usuarios y base de datos quedan igual.

## Capturas

Pantallas de la versión V13.1 con **datos ficticios** (personas, montos y obras de ejemplo).

![Portada: panel Hoy en escritorio y celular](docs/capturas/01_portada.png)

![Reloj facial Hikvision: sincronización y entradas y salidas calculadas](docs/capturas/02_reloj_facial.png)

![Quincena: horas, extras y estimado a pagar](docs/capturas/03_quincena.png)

![Legajos y control de documentación por trabajador](docs/capturas/04_legajos_documentacion.png)

![Economía de la obra: costos, resultado, facturado y cobrado](docs/capturas/05_economia_obra.png)

---

Hecho por **Valeria García** · [GitHub](https://github.com/Valepf) · [LinkedIn](https://www.linkedin.com/in/valeria-garcia-067438252/)
