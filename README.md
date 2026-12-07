# Condoku · Administración de condominios

> Cuotas, cobranza, contabilidad de partida doble, portería con código QR y
> soporte técnico, en un solo sistema pensado para el teléfono. Para
> Hispanoamérica, empezando por Venezuela, y listo para adaptarse a otros
> países sin inconvenientes.

**Estado:** en producción, con demo pública de 8 perfiles ·
**Sistema propietario** de Kusarive Solutions LLC ·
[English version](README.en.md) ·
[Página de presentación](https://rjblancos.github.io/condoku-showcase/) ·
**[Probar la demo en vivo](https://demo.condoku.com)** ·
**[Descargar la presentación en PDF](presentacion/Condoku-presentacion.pdf)**

---

![Panel del administrador](capturas/admin-panel.jpg)

*El administrador ve de un vistazo lo recaudado en el mes, la morosidad, los
tickets abiertos y quién está dentro ahora. Condominio de ejemplo de la demo
pública, con datos inventados.*

## Qué resuelve

Administrar un condominio hoy es un rompecabezas: hojas de cálculo que solo
entiende quien las hizo, comprobantes de pago que se pierden en un chat, una
tasa del dólar que cambia todos los días y nadie anota, y un cuaderno de
portería que nadie puede consultar desde su casa. El resultado son
propietarios que no saben cuánto deben y una junta que no confía en unas
cuentas que solo el administrador puede revisar.

Condoku reúne cobranza, contabilidad, comunicación y portería en una sola
plataforma: cada acción queda registrada, cada cifra se puede auditar, y cada
persona ve exactamente lo que le corresponde.

## Qué hace

- **Cobranza con comprobante.** El propietario sube su comprobante y el
  administrador lo aprueba con un clic. El pago se aplica solo a los recibos
  más antiguos con saldo, el saldo se actualiza al momento y hay un aviso en
  cada paso.
- **Contabilidad de partida doble real.** Libro diario, mayor y balance de
  comprobación, con un asiento detrás de cada pago, gasto y recibo. Un asiento
  aprobado se corrige con un asiento de reverso, nunca editando el original.
  Los gastos se registran en borrador y se aprueban antes de afectar la cuota
  de nadie.
- **Proveedores a la vista.** Cada proveedor con su contacto, sus datos para
  pagarle y lo aprobado a su nombre; también se crean solos al registrar un
  gasto con un nombre nuevo.
- **Dólares y bolívares en cada recibo.** La tasa del día queda guardada en
  cada movimiento, así que un recibo de hace meses sigue exacto sin recalcular
  nada. El mismo mecanismo se adapta a la moneda de cada país.
- **Portería con código QR.** El propietario crea el pase desde su teléfono y
  portería lo valida escaneando el código o con un código corto de respaldo.
  Entrada, salida y foto del visitante quedan registradas; si llega alguien
  sin pase, el residente aprueba o rechaza la visita.
- **Tickets y novedades con seguimiento.** Reclamos con categoría, prioridad,
  estado y evidencia en foto o PDF, que el residente sigue hasta resueltos y
  puede reabrir; y un libro de novedades por turno, con aviso cuando la
  severidad es alta y motivo obligatorio al cerrar.
- **Documentos y comunicados con visibilidad jerárquica.** Reglamento, actas,
  balances y avisos, cada uno visible solo para administración, junta,
  propietarios o todos los residentes. Un comunicado nuevo avisa a quien puede
  verlo.
- **Torres, unidades y residentes siempre al día.** Apartamentos, locales y
  estacionamientos por torre, con alícuota proporcional al área; personas,
  vehículos y mascotas por unidad, con buscador. Mientras dure el alquiler, es
  el inquilino quien ve el estado de cuenta y paga.
- **Una cartera de condominios, una sola cuenta.** Una administradora con
  varios condominios da de alta a su equipo desde un solo lugar y cambia de
  condominio sin cerrar sesión. Los roles que manejan dinero exigen una
  segunda clave de un solo uso.
- **Soporte técnico con compromiso de tiempo.** Cuatro niveles de severidad,
  desde una hora de primera respuesta para lo más urgente, con el reloj en
  pausa mientras se espera información del cliente.

## Capturas

| Morosidad por antigüedad | Tickets |
|---|---|
| ![Morosidad](capturas/admin-morosidad.jpg) | ![Tickets](capturas/admin-tickets.jpg) |

| Ficha de unidad | Asientos contables |
|---|---|
| ![Ficha de unidad](capturas/admin-ficha-unidad.jpg) | ![Asientos](capturas/contador-asientos.jpg) |

| Balance de comprobación | Estado de cuenta del propietario |
|---|---|
| ![Balance](capturas/contador-balance.jpg) | ![Estado de cuenta](capturas/propietario-estado-cuenta.jpg) |

| Bitácora de accesos | Documentos de la junta |
|---|---|
| ![Bitácora](capturas/vigilante-bitacora.jpg) | ![Documentos](capturas/junta-documentos.jpg) |

| Comunicados | Libro de novedades |
|---|---|
| ![Comunicados](capturas/junta-comunicados.jpg) | ![Novedades](capturas/admin-novedades.jpg) |

| Cartera de la administradora | Usuarios del condominio |
|---|---|
| ![Contexto](capturas/administradora-contexto.jpg) | ![Usuarios](capturas/admin-usuarios.jpg) |

| Proveedores | Asiento nuevo, con buscador de cuentas |
|---|---|
| ![Proveedores](capturas/contador-proveedores.jpg) | ![Asiento nuevo](capturas/contador-asiento-nuevo.jpg) |

**En el teléfono:**

<p>
<img src="capturas/movil/propietario-estado-cuenta.jpg" alt="Estado de cuenta del propietario" width="190">
<img src="capturas/movil/propietario-pase-qr.jpg" alt="Pase de visita con código QR" width="190">
<img src="capturas/movil/propietario-ticket.jpg" alt="Ticket resuelto" width="190">
<img src="capturas/movil/vigilante-porteria.jpg" alt="Portería en el teléfono del vigilante" width="190">
</p>

Capturas de la demo pública, con un condominio de ejemplo y datos inventados.

## Perfiles

Cada perfil se prueba en la demo pública con un clic, sin contraseña: cada
visitante recibe su propio condominio completo y puede cambiar de rol.

| Perfil | Qué hace | Demo |
|---|---|---|
| Administrador | Condominio, cobranza, contabilidad, usuarios y comunicados. | [Entrar](https://demo.condoku.com/demo/administrador) |
| Propietario | Su estado de cuenta, sus pagos, sus pases de visita y sus tickets. | [Entrar](https://demo.condoku.com/demo/propietario) |
| Vigilante | Valida pases, registra visitantes y ve quién está dentro ahora. | [Entrar](https://demo.condoku.com/demo/vigilante) |
| Contador | Libro diario, mayor, balance de comprobación, pagos y gastos. | [Entrar](https://demo.condoku.com/demo/contador) |
| Junta | Consulta cuentas, documentos y novedades, sin editar. | [Entrar](https://demo.condoku.com/demo/junta) |
| Inquilino | El estado de cuenta de su unidad mientras dure el alquiler. | [Entrar](https://demo.condoku.com/demo/inquilino) |
| Conserje | El libro de novedades de su turno y la portería. | [Entrar](https://demo.condoku.com/demo/conserje) |
| Administradora | Varios condominios desde una sola cuenta. | [Entrar](https://demo.condoku.com/demo/administradora) |

El sistema tiene 11 roles en total; la demo pública muestra estos 8.

## Garantías técnicas

| Área | Qué garantiza el sistema |
|---|---|
| **Aislamiento multicondominio** | Una administradora gestiona varios condominios desde una cuenta, pero los datos de uno nunca se mezclan con los de otro. |
| **Doble autenticación** | Quien administra dinero o datos de varios condominios necesita una segunda clave de un solo uso, además de su contraseña. |
| **Bitácora que nadie puede borrar** | Cada acción importante queda en una tabla de solo inserción: ni un administrador puede editarla después. |
| **Contabilidad que no se reescribe** | Un asiento ya contabilizado se corrige con un asiento de reverso, nunca editando el original. |
| **Permisos granulares** | 54 permisos independientes, 40 de ellos ajustables por rol: cada pantalla exige el suyo. |
| **Calidad** | 2.597 pruebas automatizadas verifican el aislamiento, los permisos y los cálculos contables antes de cada cambio. |

## Construido con

| Lenguaje | Dónde |
|---|---|
| **PHP** | Lógica: cobranza, contabilidad, portería, permisos y aislamiento multicondominio |
| **PHP (plantillas)** | Las pantallas, pensadas primero para el teléfono |
| **SQL** | Almacenamiento multicondominio |

La barra de lenguajes de GitHub mide solo los ficheros de este repositorio, que
es documentación.

## En cifras

- **14 módulos** en un solo sistema.
- **11 roles**, cada uno con su pantalla (8 en la demo pública).
- **54 permisos** granulares.
- **2.597 pruebas automatizadas**, sin fallos.

## ¿Listo para ponerle orden a las cuentas de tu condominio?

Entra a la demo pública ahora mismo, o escríbenos y te mostramos el sistema con
un condominio armado para tu caso: cuántos condominios administras y qué te
pesa más hoy, cobranza, contabilidad o portería.

- Demo: [demo.condoku.com](https://demo.condoku.com)
- Web: [condoku.com](https://condoku.com)
- Correo: [info@condoku.com](mailto:info@condoku.com)
- Presentación: [PDF](presentacion/Condoku-presentacion.pdf)

## Novedades

- **7-dic-2026** · Proveedores como módulo propio de contabilidad, con sus datos de pago y lo aprobado a cada uno; las listas largas, como las cuentas contables, se buscan escribiendo, y cada asiento admite las líneas que haga falta.
- **5-dic-2026** · Demo pública con un clic por rol, sin contraseña: cada visitante recibe su propio condominio completo, con todos los estados de cada módulo.
- **5-nov-2026** · Evidencia en foto o PDF en tickets y novedades, foto del visitante en portería, mascotas por unidad y buscador en unidades, directorio y tickets.
- **2-nov-2026** · En producción.
- **30-oct-2026** · Documentos y comunicados con visibilidad jerárquica por rol.
- **29-oct-2026** · Publicación de la vitrina, con su presentación en PDF.

Registro completo: [CHANGELOG.md](CHANGELOG.md).

© 2026 Kusarive Solutions LLC. Ver [LICENSE](LICENSE).
