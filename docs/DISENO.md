# Documento de diseño: Vaquita

## Problema

Las personas no siempre saben con exactitud cuánto le deben a sus amigos. En viajes, comidas o departamentos compartidos, cada uno paga cosas distintas y después es difícil reconstruir cuánto puso cada uno y quién le debe a quién.

## Qué entra en la primera versión

- Web app que funcione bien desde el celular.
- Registro e inicio de sesión con email y contraseña.
- Crear un grupo.
- Invitar personas al grupo con un link (para compartir por WhatsApp).
- Cargar un gasto: quién pagó, cuánto, en qué moneda y entre quiénes se divide.
- Los gastos se dividen en partes iguales.
- Cada gasto tiene su propia moneda.
- Editar y borrar gastos.
- Ver saldos: cuánto debe cada persona y a quién, separados por moneda (sin convertir entre monedas).
- Registrar un pago para saldar una deuda.

## Qué NO entra en la primera versión

- App nativa en tiendas (App Store / Google Play).
- Dividir un gasto en partes distintas.
- Conversión entre monedas.
- Subir foto del ticket.
- Notificaciones.
- Simplificar deudas para minimizar transferencias.

## Preguntas abiertas

- Si alguien reenvía el link de invitación a otras personas, ¿cualquiera que lo abra puede entrar al grupo? ¿El link debería vencer?
- ¿Qué pasa si la persona invitada todavía no tiene cuenta? ¿Se registra al abrir el link?
- Un gasto de $100 entre 3 personas: ¿quién paga el centavo que sobra?
- ¿Qué pasa si alguien quiere salir de un grupo y todavía tiene deudas?
- Si se edita o borra un gasto, ¿se guarda un historial de cambios?
