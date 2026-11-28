[English](README.md) · **Español**

# Vcity Desk

**Tus tiendas de Vcity en tu escritorio.** Una app nativa para quienes administran tiendas en
[Vcity](https://vcity.io), de [Otherwise Technologies LLC](https://otherwisetech.com).

Las conversaciones de todas tus tiendas, los pedidos de hoy y la agenda en una sola ventana, con
notificaciones de escritorio, un contador en el Dock y un ícono en la barra de menús que sigue
atento aunque cierres la ventana.

> **Este repositorio solo tiene builds y documentación.** Vcity Desk es software propietario de
> código cerrado; el código no está aquí. Aquí encuentras las descargas, las notas de cada versión
> y el lugar para reportar problemas.

> **Beta.** Es la primera versión pública. Necesitas una cuenta de Vcity con acceso al menos a una
> tienda.

## Qué hace

- **Inicio**: el panel de la tienda (visitas, productos más vistos, lo que requiere atención) con
  la tarjeta del asistente, como en vcity.io.
- **Bandeja**: las conversaciones con clientes de todas tus tiendas, en vivo, con respuestas rápidas
  compartidas con la bandeja web; una notificación cuando llega un mensaje (al hacer clic se abre la
  conversación).
- **Pedidos** y **Calendario**: los pedidos de hoy; reuniones, reservas y eventos por mes, semana o
  día; aprueba, reprograma o cancela reservas.
- **Proyectos**: los tableros kanban de la tienda, con arrastrar y soltar, detalle de tarjetas,
  listas de tareas, comentarios y @menciones.
- **Equipo**: el chat del equipo (canales, mensajes directos, hilos, reacciones).
- **CRM**: clientes, etiquetas, notas, embudo de negocios, seguimientos y audiencias.
- **Knowledge Vault**: la wiki de la tienda con `[[wikilinks]]`, búsqueda, vista de grafo y, si
  quieres, sincronización en ambos sentidos con una carpeta de tu computador (Obsidian puede abrirla).
- **Panel de IA** (⌘J): Vcity AI, el mismo asistente de vcity.io.
- ⌘K busca pantallas, tiendas y páginas. En español, inglés, alemán, griego, francés, italiano,
  portugués, ruso y chino.

## Descargar e instalar

Requisitos: **macOS 11 o posterior en un Mac con Apple silicon** (M1 o posterior). Las versiones
para Mac con Intel, Windows y Linux llegan **pronto**.

1. Descarga **[vcity-desk-macos-arm64.zip](https://github.com/owsas/vcity-desk-releases/releases/latest/download/vcity-desk-macos-arm64.zip)**
   (o elige una versión en [Releases](https://github.com/owsas/vcity-desk-releases/releases)).
2. Abre el `.zip` y arrastra **Vcity Desk** a la carpeta **Aplicaciones**.
3. **La primera vez**, haz clic derecho (o Control-clic) sobre **Vcity Desk** → **Abrir** → **Abrir**.
   La app tiene firma *ad hoc* y todavía no está notarizada por Apple, por eso macOS pregunta. Si
   macOS solo ofrece "Listo" o "Mover a la papelera" (macOS 15 o posterior), ve a **Ajustes del
   Sistema → Privacidad y seguridad** y pulsa **Abrir igualmente**. Después se abre normal.
4. Pulsa **Iniciar sesión**: el navegador abre vcity.io para aprobar el dispositivo, igual que la
   herramienta de línea de comandos `vcity`.

También puedes instalarla y mantenerla al día con **Otherwise Hub**, el instalador gratuito de las
apps de Otherwise ([otherwisetech.com](https://otherwisetech.com)).

Para comprobar la descarga, cada release trae un archivo `.sha256`:

```
shasum -a 256 -c vcity-desk-macos-arm64.zip.sha256
```

## Privacidad

- Vcity Desk solo se conecta a vcity.io (su API pública y su servidor en tiempo real), con tu propia
  cuenta. Tu sesión se guarda en el llavero de macOS; al cerrar sesión, se revoca.
- Para abrir al instante y poder leer sin conexión, guarda una caché de las últimas pantallas que
  abriste en la carpeta de caché de tu usuario, que solo tú puedes leer. Puedes borrarla sin problema.
- La app no tiene rastreo ni analítica. Revisa en vcity.io si hay una versión nueva al abrir y cada
  pocas horas; nunca descarga ni instala nada por su cuenta.

## Reportar un problema o pedir una función

Abre un [issue](https://github.com/owsas/vcity-desk-releases/issues/new/choose) con el formulario de
error o de función. **Los issues son públicos: nunca incluyas datos personales ni de tus clientes**
(nombres, correos, teléfonos, mensajes, pedidos, datos de la tienda, rutas de tu computador). Tapa
esos datos en las capturas. Nunca te pediremos tu contraseña ni los datos de tus clientes.

Para una vulnerabilidad de seguridad, no abras un issue: lee [SECURITY.md](SECURITY.md).

## Licencia

Software propietario. © 2026 Otherwise Technologies LLC, Wyoming, EE. UU. Todos los derechos
reservados. Ver [LICENSE](LICENSE). El uso del servicio Vcity se rige por los
[términos de Vcity](https://vcity.io/terms-and-conditions). Los componentes de terceros mantienen
sus propias licencias: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Cambios por versión:
[CHANGELOG.md](CHANGELOG.md).
